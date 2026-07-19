# Family Tree Builder: Architecture and Phased Implementation Plan

## 1. Executive Summary

Family Tree Builder will be an offline-first Windows desktop application built as a cleanly separated modular monolith. It will use .NET 10, C# 14, Avalonia UI, Entity Framework Core 10, and SQLite. The application will support multiple local accounts, with each account owning at most one active family tree.

The most technically uncertain feature is genealogy-specific graph layout. That risk will be addressed before substantial feature development by prototyping a custom Avalonia renderer with replaceable layout engines. Microsoft Automatic Graph Layout (MSAGL) will be evaluated for layout computation, but its WPF and WinForms viewers will not be used.

Development will proceed in vertical phases. Each phase ends with a runnable, tested increment and an explicit exit gate. The MVP will include local authentication, people and relationship management, an interactive focused-person tree view, profile images, PDF export, backup and restore, diagnostics, and a Windows installer.

## 2. Finalized Product Decisions

- Target Windows 10 22H2 and Windows 11 on x64.
- Publish as a self-contained Windows application.
- Package the application with a per-user Inno Setup installer.
- Updates will be downloaded and installed manually in the MVP.
- Authentication is a simple application-level username and password boundary.
- Passwords cannot be recovered, and there is no administrator role.
- SQLite and profile images will not be encrypted in the MVP.
- Birth and death dates are optional but, when present, are exact dates.
- The tree opens around a selected focus person instead of rendering the entire tree by default.
- The full-tree PDF format prioritizes tiled A4 or A3 poster pages with a fit-to-page overview.
- Each account may have zero or one active family tree, allowing a deleted tree to be recreated.

## 3. Recommended Architecture

Use a clean modular monolith with four production projects:

1. Domain
2. Application
3. Infrastructure
4. Desktop UI

This gives the project strong boundaries without introducing distributed-system or enterprise-framework complexity.

### 3.1 Dependency Direction

```text
FamilyTreeBuilder.Desktop ------> FamilyTreeBuilder.Application
             |                              |
             |                              v
             +--------------------> FamilyTreeBuilder.Domain

FamilyTreeBuilder.Infrastructure -> FamilyTreeBuilder.Application
FamilyTreeBuilder.Infrastructure -> FamilyTreeBuilder.Domain
```

The Desktop project references Infrastructure only in its composition root so that concrete adapters can be registered with dependency injection. UI and ViewModel code must otherwise depend on application abstractions.

### 3.2 Runtime Data Flow

```text
Avalonia View
    -> ViewModel command
    -> Application use case
    -> Domain rules
    -> Application port
    -> Infrastructure adapter
    -> SQLite / filesystem / layout engine / QuestPDF
    -> DTO or immutable result
    -> ViewModel
    -> View
```

### 3.3 Architectural Principles

- Keep business rules independent from Avalonia, EF Core, SQLite, and the filesystem.
- Keep DbContexts short-lived by using `IDbContextFactory` or an equivalent per-use-case scope.
- Never retain tracked EF entities in ViewModels.
- Use use-case-specific query and persistence interfaces rather than a generic repository.
- Do not expose `IQueryable` outside Infrastructure.
- Use plain command and query services without adding MediatR.
- Keep graph layout, screen rendering, and PDF rendering separate.
- Make long-running layout, image, backup, restore, and export operations cancellable.
- Use immutable DTOs and layout snapshots at layer boundaries.

## 4. Technology Choices

### .NET 10 and C# 14

Provide the supported LTS runtime, modern language features, current cryptographic APIs, and current EF Core support.

### Avalonia UI

Provides a native desktop UI model, XAML, compiled bindings, custom rendering, pointer input, high-DPI support, and headless testing. Although Avalonia is cross-platform, the MVP remains Windows-only.

### CommunityToolkit.Mvvm

Use it for `ObservableObject`, `RelayCommand`, and `AsyncRelayCommand`. It supplies focused MVVM primitives without requiring a larger reactive framework.

### Microsoft.Extensions.Hosting

Use the Generic Host for dependency injection, configuration, logging bootstrap, and application service lifetime management. Do not introduce ASP.NET Core.

### Entity Framework Core 10 and SQLite

EF Core provides migrations, relational constraints, projections, and transactions. SQLite is sufficient for approximately 1,000 people and several thousand relationships on a single machine.

### FluentValidation

Use it for application input and form validation. Domain invariants must still be enforced by the domain model rather than relying only on validators.

### ImageSharp

Use it to validate decoded images, correct orientation, remove unnecessary metadata, resize images, and generate thumbnails.

### QuestPDF

Use it for individual reports and tiled family-tree PDFs. Confirm Community License eligibility at release time and explicitly configure the selected license.

### Serilog

Use structured rolling-file logging for startup, migrations, persistence operations, layout timings, export timings, and failures.

### MSAGL

Evaluate only its UI-independent layout engine. Keep it behind an application interface. Do not depend on the WPF or WinForms graph viewers.

## 5. Solution Structure

```text
FamilyTreeBuilder.slnx

src/
  FamilyTreeBuilder.Domain/
    Accounts/
    Trees/
    People/
    Relationships/
    Common/

  FamilyTreeBuilder.Application/
    Accounts/
    Trees/
    People/
    Relationships/
    Visualization/
    Export/
    Backup/
    Media/
    Common/

  FamilyTreeBuilder.Infrastructure/
    Persistence/
      Configurations/
      Migrations/
      Queries/
    Authentication/
    Media/
    Visualization/
    Export/
    Backup/
    Diagnostics/
    Settings/

  FamilyTreeBuilder.Desktop/
    Views/
    ViewModels/
    Controls/
    Navigation/
    Dialogs/
    Styles/
    Assets/
    Composition/

tests/
  FamilyTreeBuilder.Domain.Tests/
  FamilyTreeBuilder.Application.Tests/
  FamilyTreeBuilder.Infrastructure.IntegrationTests/
  FamilyTreeBuilder.Desktop.Tests/

installer/
  FamilyTreeBuilder.InnoSetup/

docs/
  architecture/
    decisions/
    diagrams/
    benchmarks/
    release-runbook.md
```

## 6. Domain Model

### 6.1 User

Properties:

- `Id`
- `Username`
- `NormalizedUsername`
- `PasswordHash`
- `PasswordSalt`
- `HashAlgorithmVersion`
- `WorkFactor`
- `CreatedUtc`

Rules:

- Username is required and has a defined maximum length.
- Normalized username is unique and case-insensitive.
- Passwords are never stored in plaintext.
- Authentication failures do not reveal whether a username exists.

### 6.2 FamilyTree

Properties:

- `Id`
- `UserId`
- `Name`
- `CreatedUtc`
- `UpdatedUtc`

Rules:

- A user may own zero or one active family tree.
- A tree belongs to exactly one user.
- Deleting a tree removes its people, relationships, and managed media after confirmation.
- A user may create another tree after deletion.

### 6.3 Person

Properties:

- `Id`
- `FamilyTreeId`
- `FirstName`
- `LastName`
- `BirthDate`, nullable `DateOnly`
- `Biography`, nullable text
- `ProfileImagePath`, nullable relative path
- `IsDeceased`
- `DeathDate`, nullable `DateOnly`
- `CreatedUtc`
- `UpdatedUtc`

Rules:

- At least a first name should be required; the exact name policy should remain easy to relax later for unknown historical people.
- Birth and death dates may be unknown.
- Death date cannot precede birth date.
- A death date implies `IsDeceased = true`.
- A deceased person may have an unknown death date.
- Age and lifespan are derived, never persisted.
- A person belongs to one tree.

### 6.4 Relationship

Properties:

- `Id`
- `FamilyTreeId`
- `SourcePersonId`
- `TargetPersonId`
- `Type`
- `CreatedUtc`

Initial relationship types:

- `Parent`
- `Spouse`

`Child` is not stored as a duplicate row. It is the inverse application and UI projection of a `Parent` relationship.

Rules:

- Parent edges point from parent to child.
- Spouse relationships are symmetric.
- Spouse endpoints are placed into canonical order before persistence.
- Self-relationships are invalid.
- Duplicate relationships are invalid.
- Parent relationships cannot create an ancestry cycle.
- Relationship endpoints must belong to the same family tree.
- Multiple spouses are supported.
- Do not enforce gender roles.
- Do not enforce a maximum of two parents.
- Unknown parents and single-parent structures are valid.

### 6.5 Aggregate and Consistency Strategy

The FamilyTree is the conceptual consistency boundary, but the complete graph should not be loaded as one tracked EF aggregate for every operation.

Relationship validation should load a compact graph snapshot containing person identifiers and relationship edges. Validation and persistence then occur in one database transaction.

Future relationship types should be governed by strategies describing:

- Directionality
- Symmetry
- Inverse display name
- Validation rules
- Layout behavior
- Display styling

Do not add an unstructured JSON metadata column merely to claim extensibility. Add strongly typed fields and migrations when a future feature requires them.

## 7. Database Schema

### 7.1 Tables

#### Users

- Primary key: `Id`
- Unique index: `NormalizedUsername`

#### FamilyTrees

- Primary key: `Id`
- Foreign key: `UserId -> Users.Id`
- Unique index: `UserId`

#### People

- Primary key: `Id`
- Foreign key: `FamilyTreeId -> FamilyTrees.Id`
- Alternate or composite key: `(FamilyTreeId, Id)` for endpoint ownership constraints

#### Relationships

- Primary key: `Id`
- Foreign key: `FamilyTreeId -> FamilyTrees.Id`
- Composite foreign key: `(FamilyTreeId, SourcePersonId) -> People(FamilyTreeId, Id)`
- Composite foreign key: `(FamilyTreeId, TargetPersonId) -> People(FamilyTreeId, Id)`

The composite foreign keys prevent cross-tree edges even if application validation is bypassed.

### 7.2 Constraints

- Unique normalized username.
- At most one tree for each user.
- Source and target people must differ.
- Relationship type must be supported.
- Spouse endpoints must use canonical ordering.
- Death date must not precede birth date.
- Unique relationship tuple `(FamilyTreeId, Type, SourcePersonId, TargetPersonId)`.

Ancestry cycles require domain or application graph validation because they cannot be expressed as a simple SQLite constraint.

### 7.3 Indexes

- `Users(NormalizedUsername)`, unique.
- `FamilyTrees(UserId)`, unique.
- `People(FamilyTreeId, LastName, FirstName)`.
- `People(FamilyTreeId, BirthDate)`.
- `Relationships(FamilyTreeId, SourcePersonId, Type)`.
- `Relationships(FamilyTreeId, TargetPersonId, Type)`.
- Unique `Relationships(FamilyTreeId, Type, SourcePersonId, TargetPersonId)`.

### 7.4 EF Core Configuration

- Use `IEntityTypeConfiguration<T>` classes in Infrastructure.
- Keep persistence annotations out of Domain where possible.
- Configure explicit column sizes, conversions, indexes, constraints, and delete behaviors.
- Use migrations generated from the Infrastructure project.
- Enable SQLite foreign keys.
- Enable WAL mode and a bounded busy timeout.
- Use transactions for multi-row operations.
- Use `AsNoTracking` and DTO projections for reads.
- Avoid lazy-loading proxies and hidden N+1 query behavior.
- Apply reviewed migrations during startup only after making a pre-migration backup.
- If migration fails, preserve existing data and show a recovery-oriented startup error.

### 7.5 Ownership Enforcement

Every people and relationship query must include the authenticated user and tree ownership predicate. Mutating use cases must recheck ownership before changing data.

Ownership must be tested at three levels:

1. Application policy and use-case tests.
2. Persistence query scoping.
3. Database relationship endpoint constraints.

## 8. Storage Strategy

### 8.1 Internal Application Data

Store internal data under:

```text
%LOCALAPPDATA%/FamilyTreeBuilder/
  Data/
    family-tree.db
  Media/
    {treeId}/
      {personId}/
        profile.ext
        thumbnail.ext
  Logs/
  Backups/
  Settings/
    appsettings.json
```

Only generated relative media paths should be stored in SQLite. Absolute paths make backup, restore, and machine migration fragile.

### 8.2 Image Processing

On import:

1. Decode the file with ImageSharp rather than trusting its extension.
2. Reject unsupported formats, unreasonable dimensions, and excessive decoded pixel counts.
3. Correct orientation.
4. Strip unnecessary metadata.
5. Generate a bounded display image.
6. Generate a small graph thumbnail.
7. Write to a temporary path.
8. Atomically rename into the managed media directory.

Graph rendering should use thumbnails, never original images. Use a bounded lazy cache and a placeholder when an image is absent or corrupt.

### 8.3 Exports

PDF exports go to a user-selected directory, defaulting to:

```text
%USERPROFILE%/Documents/Family Tree Builder/Exports
```

Exports are user artifacts and are not authoritative application data.

### 8.4 Backup Format

Use a versioned `.ftbackup` ZIP containing:

- A consistent SQLite Online Backup snapshot.
- Managed media files.
- A manifest containing backup format and application schema versions.
- Checksums for included files.
- Required restorable settings.

Do not include logs or generated PDFs.

Restore should:

1. Validate the archive and manifest.
2. Extract into a staging directory.
3. Verify checksums and database integrity.
4. Close the live database.
5. Preserve current data as a rollback backup.
6. Atomically replace the data and media directories.
7. Reopen and validate the restored database.

## 9. Security Design

### 9.1 Threat Model

MVP authentication prevents one app user from casually opening another app user's tree through the application. It does not defend against someone who can directly read files from the Windows profile or disk.

The application will rely on Windows per-user directory permissions and optional BitLocker for protection outside the application. This limitation should be stated clearly in documentation.

### 9.2 Password Storage

- Use the built-in PBKDF2 implementation with HMAC-SHA256.
- Generate a cryptographically random salt for each account.
- Store hash algorithm version and work factor with the hash.
- Calibrate the work factor at startup or release time to target approximately 250 ms on the reference machine.
- Compare hashes in constant time.
- Support transparent rehashing after successful login when policy changes.
- Use generic invalid-credentials messages.
- Add a modest in-memory delay after repeated failed attempts.

### 9.3 Account Lifecycle

- Registration is available from the login screen.
- Password changes require a valid authenticated session and current password confirmation.
- There is no password recovery.
- There is no administrator or password reset role.
- Optional account deletion requires strong confirmation and should offer backup first.

### 9.4 Sensitive Logging

Do not log:

- Plaintext passwords.
- Password hashes or salts.
- Biographies.
- Image contents.
- Full person names in normal operational logs.

## 10. UI and MVVM Architecture

### 10.1 Application Shell

The Avalonia `App` will:

1. Build and start the Generic Host.
2. Configure logging and services.
3. Initialize storage paths.
4. Run startup checks and migrations.
5. Resolve and display the main window.

The main window hosts a `ShellViewModel` whose current page is controlled by an `INavigationService`.

Use an `IDialogService` for modal editors and confirmations. A small `SessionContext` owns the authenticated UserId and active TreeId and is cleared completely on logout.

### 10.2 ViewModel Rules

- ViewModels do not reference Views.
- Views do not resolve services through a static service locator.
- Use `ObservableObject`, `RelayCommand`, and `AsyncRelayCommand`.
- Disable duplicate submissions while commands are running.
- Cancel stale loads and layouts.
- Expose validation and operation errors as presentation state.
- Marshal only final observable state changes to the UI thread.

### 10.3 Screens

#### Login and Registration

- Username and password fields.
- Login action.
- Registration action.
- Generic invalid-credentials error.
- Local retry delay after repeated failures.
- No forgotten-password option.

#### Dashboard

Because each user has one tree, this is a dashboard rather than a tree-selection list.

- Current tree summary or empty state.
- Create tree.
- Open tree.
- Delete tree and create a new one.
- Backup and restore entry points.
- Change password.
- Logout.

#### Family Tree Workspace

- Fixed command toolbar.
- Zoom controls.
- Focus-person picker.
- Generation-depth control.
- Fit-view and fit-entire-tree actions.
- Custom graph viewport.
- Selection/details inspector.
- Contextual person and relationship actions.

#### Person Editor

- First and last name.
- Nullable birth and death dates.
- Deceased state.
- Biography.
- Replace, crop, or remove profile image.
- Validation summary.
- Save and cancel.
- Delete with relationship impact preview.

#### Relationship Editor

- Selected person context.
- Existing-person picker or create-person flow.
- Parent, child, or spouse selection from the selected person's perspective.
- Explanation of the inferred inverse relationship.
- Duplicate and cycle validation.
- Relationship removal confirmation.

#### Export and Settings

- Individual person report.
- Full-tree export.
- Page size and tile options.
- Output location.
- Backup and restore.
- Open log folder.
- Build diagnostic bundle.
- Basic theme and display preferences.
- Application and database schema versions.

### 10.4 Accessibility and Interaction

- Provide keyboard navigation and visible focus.
- Give controls accessible names.
- Provide zoom buttons in addition to pointer-wheel gestures.
- Support high-DPI displays.
- Include loading, empty, validation, and recoverable error states.
- Provide a person picker or list fallback for navigation outside the current viewport.

## 11. Visualization Approach

### 11.1 Recommendation

Use a hybrid architecture:

- Custom Avalonia rendering and interaction.
- Replaceable graph layout adapter.
- MSAGL as the first candidate layout engine.
- A custom deterministic pedigree-layer algorithm as the fallback.

Do not build the application around a generic graph editor control. Family trees have spouse grouping, co-parent junctions, generations, and remarriage structures that generic directed graph layouts do not model naturally.

### 11.2 TreeViewportControl

The custom Avalonia control owns:

- Drawing nodes, connectors, labels, and images.
- World-to-screen transforms.
- Pointer capture and panning.
- Pointer-wheel and button zooming.
- Hit testing.
- Keyboard selection.
- Viewport culling.
- Semantic zoom.
- Selection and hover states.

Avoid creating one Avalonia control for every person. Draw graph content through `DrawingContext` to reduce visual-tree overhead.

### 11.3 Layout Snapshot

Define an immutable UI-independent snapshot containing:

- World bounds.
- Person node rectangles.
- Virtual union or co-parent nodes.
- Connector routes.
- Generation or rank information.
- Person and edge lookup maps.
- Layout revision and focus parameters.

Both screen rendering and full-tree PDF export consume this snapshot.

### 11.4 Family Layout Transformation

Before running a generic layered layout:

1. Convert parent relationships into directed generation edges.
2. Group spouses or shared parents through virtual union nodes.
3. Keep partners on the same rank.
4. Connect children from the family junction rather than from arbitrary individual edges.
5. Pack disconnected components separately.

This transformation is essential for an Ancestry-like result.

### 11.5 Layout Prototype Gate

Evaluate MSAGL layered or Sugiyama layout against a custom pedigree algorithm using deterministic fixtures:

- One person.
- Ten-person family.
- One hundred people.
- One thousand people.
- Multiple spouses.
- Shared children.
- Remarriage.
- Missing parent or spouse.
- Same-sex spouses.
- Disconnected components.

Acceptance criteria:

- No node overlaps.
- Stable output for identical input.
- Partners appear together.
- Parent-child routes remain understandable.
- The operation is cancellable.
- Full layout meets the agreed performance budget.
- Memory remains bounded.

If MSAGL meets these requirements, use it with family-specific preprocessing and postprocessing. Otherwise, replace only the layout adapter.

### 11.6 Large-Tree Performance

- Open around a focus person and nearby generations.
- Allow users to expand depth or fit the complete tree.
- Recompute layout only after structural changes.
- Cache by tree revision, focus person, and generation depth.
- Run layout on a background thread and discard stale results.
- Cull nodes outside the visible world rectangle.
- Use a spatial index for node and edge hit testing.
- Render reduced node content at low zoom.
- Use thumbnails and a bounded bitmap cache.

Initial performance targets on a documented reference PC:

- Focused tree load below 300 ms.
- One-thousand-person full layout below 2 seconds.
- Immediate cancellation response.
- Approximately 60 frames per second while panning and zooming after layout.

The Phase 0 benchmark may adjust these targets based on measured hardware and package behavior.

## 12. PDF Export

### 12.1 Individual Report

Use QuestPDF portrait pages containing:

- Name and profile image.
- Birth, death, age, or lifespan information.
- Biography.
- Immediate parent, spouse, and child relationships.
- Header, footer, and page numbers.

Allow normal automatic pagination for long biographies.

### 12.2 Full-Tree Report

Use the same `TreeLayoutSnapshot` as the interactive view. Do not export a screenshot.

Render A4 or A3 landscape tiles with:

- Printable margins.
- Approximately 10 mm overlap.
- Row and column coordinates.
- Crop or alignment marks.
- Page numbers.
- Legend.
- Optional first-page fit-to-page overview.

Map world coordinates to printable tile rectangles and clip graph content consistently at tile boundaries.

### 12.3 Export Reliability

- Downsample profile images to an appropriate print resolution.
- Generate exports in a cancellable background operation.
- Report progress.
- Write to a temporary file.
- Move into place only after successful generation.
- Clean up temporary files after cancellation or failure.

Test long biographies, missing or corrupt images, non-ASCII names, tile-boundary connectors, repeated images, and the 1,000-person memory envelope.

## 13. Logging and Diagnostics

### 13.1 Logging

Serilog writes structured daily rolling files under LocalAppData with size and retention limits.

Include:

- Application version.
- Runtime and OS information.
- Session correlation identifier.
- Startup and shutdown.
- Migration and database integrity events.
- Query and command timings without personal content.
- Layout timings and graph sizes.
- Image processing timings.
- Backup, restore, and export outcomes.
- Exceptions and recovery actions.

### 13.2 Error Handling

- Handle domain and validation failures near the ViewModel.
- Translate infrastructure failures at the application boundary.
- Handle unhandled UI, AppDomain, and task exceptions at the Desktop host.
- Show user-friendly actionable messages.
- Keep detailed exception information in logs.

### 13.3 Offline Diagnostic Bundle

Provide an explicit user action to create a sanitized diagnostic ZIP containing:

- Selected log files.
- Application version.
- .NET runtime and Windows version.
- Database migration version.
- Settings schema version.

Do not include the database, media, biographies, names, or password data. There will be no automatic crash upload.

## 14. Testing Strategy

### 14.1 Domain Unit Tests

- Birth and death date invariants.
- Age and lifespan calculation.
- Parent direction and child inverse projection.
- Spouse canonicalization.
- Self-link prevention.
- Duplicate prevention.
- Ancestry cycle detection.
- Multiple spouses.
- Shared children and graph traversal.

### 14.2 Application Unit Tests

- FluentValidation rules.
- Ownership guards.
- Session clearing.
- Command and query orchestration.
- Cancellation and stale-result handling.
- Image and database failure compensation.
- Tree deletion and backup prompting behavior.

Use deterministic clocks, IDs, and fake ports where appropriate.

### 14.3 Integration Tests

Use temporary real SQLite database files and filesystem sandboxes. Do not use EF InMemory as proof of relational persistence behavior.

Cover:

- Migrations.
- Foreign keys and check constraints.
- Unique indexes.
- Cascades.
- Ownership-scoped queries.
- Cross-tree relationship rejection.
- Transactions.
- Backup and restore.
- Media staging and cleanup.
- Startup recovery after failed migration.

### 14.4 UI Tests

Use Avalonia.Headless for:

- Bindings.
- Validation display.
- Commands.
- Navigation.
- Dialog state.
- Pointer, wheel, and keyboard input.
- Tree selection and focus behavior.

Use the Skia headless renderer and Verify.Avalonia for visual snapshots of:

- Person nodes.
- Spouse and parent connectors.
- Multiple-spouse families.
- Empty and loading states.
- Different DPI and theme states.

### 14.5 Performance Tests

Build deterministic synthetic fixtures containing 100, 500, and 1,000 people. Record:

- Database load time.
- Layout time.
- Layout cancellation latency.
- Pan and zoom frame behavior.
- Peak memory.
- Thumbnail throughput.
- Full-tree PDF generation time and memory.

### 14.6 Manual Release Tests

- Windows 10 and Windows 11.
- Fresh install and upgrade.
- High-DPI displays.
- Installer permissions.
- Migration rollback behavior.
- Tiled PDF print assembly.
- Corrupt image, database, and backup behavior.
- Disk-full behavior.
- Offline operation.

## 15. Deployment and Updates

### 15.1 Publishing

Publish an untrimmed self-contained `win-x64` application.

Do not enable Native AOT or aggressive trimming in the MVP. Avalonia, EF Core, QuestPDF, and other reflection-sensitive dependencies make these optimizations an unnecessary compatibility risk initially.

### 15.2 Installer

Use an Inno Setup per-user installer that:

- Installs application binaries outside LocalAppData user data.
- Adds Start Menu shortcuts.
- Includes icons and version metadata.
- Does not require the user to install .NET.
- Preserves user data during normal uninstall.
- Offers a separately confirmed option to remove user data.

### 15.3 Migration Strategy

On startup:

1. Acquire a single-application instance or database migration lock.
2. Inspect pending migrations.
3. Create a pre-migration backup.
4. Apply reviewed migrations.
5. Run a lightweight integrity check.
6. Start the normal UI.

If migration fails, do not continue with a partially upgraded database. Preserve the backup and provide recovery instructions.

### 15.4 Updates

MVP updates are manual:

1. Publish a new signed or checksummed installer artifact.
2. User downloads and runs it.
3. Installer replaces application binaries.
4. Startup migration upgrades user data after making a backup.

Automatic updates may be added later behind a dedicated updater abstraction.

## 16. Phased Implementation Roadmap

## Phase 0: Architecture Baseline and Risk Spikes

### Phase 0 Goals

- Finalize major technical decisions.
- Resolve graph-layout uncertainty early.
- Establish measurable performance budgets.

### Phase 0 Work

1. Record architecture decision records for:
   - Project dependency boundaries.
   - Graph-edge semantics.
   - Ownership enforcement.
   - Storage paths.
   - Password hashing.
   - Layout abstraction.
   - PDF tiling.
   - Installer selection.
2. Produce system, domain, schema, and data-flow diagrams.
3. Build an isolated Avalonia custom-rendering and pointer-input spike.
4. Compare MSAGL and a custom pedigree-layer layout using synthetic family fixtures.
5. Prototype QuestPDF tiled rendering from a layout snapshot.
6. Benchmark ImageSharp thumbnail generation and image limits.
7. Verify package compatibility with .NET 10 and licensing requirements.

### Phase 0 Exit Gate

- Layout engine direction is chosen with benchmark evidence.
- Multiple spouses and shared-child families render understandably.
- The 1,000-person fixture meets provisional time and memory targets.
- No production feature work begins with unresolved layout overlap or routing failures.

## Phase 1: Runnable Foundation

### Phase 1 Goals

- Create a clean, runnable desktop solution.
- Establish logging, persistence, configuration, navigation, and test infrastructure.

### Phase 1 Work

1. Scaffold production and test projects.
2. Add central package and build settings.
3. Configure nullable reference types and analyzers.
4. Configure Generic Host and dependency-injection modules.
5. Configure Serilog.
6. Create the Avalonia shell and navigation service.
7. Implement storage path initialization.
8. Add DbContext, initial schema, migrations, and migration runner.
9. Add application settings storage.
10. Add startup error handling and a basic About or health view.
11. Add build and test automation.

### Phase 1 Exit Gate

- The solution builds cleanly.
- All tests pass.
- The blank shell starts on supported Windows versions.
- Fresh and existing databases migrate correctly.
- Logs and settings are written to the correct directories.
- Architecture dependency tests prevent invalid project references.

## Phase 2: Accounts and Tree Lifecycle

### Phase 2 Goals

- Implement local authentication and strict tree ownership.
- Allow each account to create and manage one active tree.

### Phase 2 Work

1. Implement User and FamilyTree domain rules.
2. Implement versioned PBKDF2 hashing and verification.
3. Implement registration, login, logout, and password change.
4. Implement the session context.
5. Implement ownership-scoped account and tree persistence.
6. Add retry throttling.
7. Build login and registration screens.
8. Build the dashboard.
9. Implement create, open, delete, and recreate tree workflows.
10. Add typed destructive confirmation and optional backup prompt.

### Phase 2 Exit Gate

- Two accounts cannot read or modify each other's trees through any use case.
- Password records are salted, hashed, and versioned.
- Logout clears all user and tree state.
- Login and tree lifecycle pass unit, SQLite integration, and headless UI tests.

## Phase 3: People and Media

### Phase 3 Goals

- Deliver complete person management and reliable profile-image storage.

### Phase 3 Work

1. Implement Person domain rules.
2. Implement create, read, update, and delete use cases.
3. Implement person validators.
4. Implement age and lifespan calculation.
5. Build person list and picker queries.
6. Build the person editor.
7. Add deletion impact preview.
8. Implement ImageSharp import, normalization, and thumbnails.
9. Implement atomic image replacement and removal.
10. Implement missing-file placeholders and orphan reconciliation.

### Phase 3 Exit Gate

- Nullable date and deceased rules are consistent.
- Failed saves do not lose existing media or leave unmanaged files.
- A 1,000-person read fixture does not trigger N+1 queries.
- Person editor and validation tests pass.

## Phase 4: Relationship Graph

### Phase 4 Goals

- Deliver correct graph semantics before visualization depends on them.

### Phase 4 Work

1. Implement canonical parent and spouse persistence.
2. Implement child inverse projection.
3. Implement compact graph snapshot loading.
4. Implement self-link, duplicate, cross-tree, and cycle validation.
5. Implement relationship removal.
6. Build the relationship editor.
7. Build selected-person relationship summaries.
8. Cover multiple spouses, shared children, missing parents, same-sex spouses, and disconnected people.

### Phase 4 Exit Gate

- Domain fixtures cover complex family structures.
- Database constraints backstop application rules.
- Repeated or concurrent commands are idempotent or return understandable conflicts.
- Invalid cycles and cross-tree links cannot be persisted.

## Phase 5: Interactive Tree Visualization

### Phase 5 Goals

- Deliver the primary interactive family-tree experience.

### Phase 5 Work

1. Implement domain-to-layout graph transformation.
2. Implement the layout adapter chosen in Phase 0.
3. Implement immutable layout snapshots.
4. Implement layout caching and tree-revision invalidation.
5. Implement cancellable background layout.
6. Build `TreeViewportControl` rendering.
7. Add viewport culling and spatial hit testing.
8. Add pan, zoom, fit, focus, and generation-depth controls.
9. Add semantic zoom.
10. Add selection and details inspector integration.
11. Add person and relationship actions from nodes.

### Phase 5 Exit Gate

- The 1,000-person fixture meets agreed performance budgets.
- Structural edits invalidate and update layout without stale results.
- Mouse, wheel, keyboard, and selection tests pass.
- Visual snapshots cover representative family structures and DPI states.

## Phase 6: Export, Backup, Restore, and Settings

### Phase 6 Goals

- Make family data portable, printable, and recoverable.

### Phase 6 Work

1. Implement the individual person QuestPDF report.
2. Implement tiled full-tree PDF export from the shared layout snapshot.
3. Add A4 and A3 page options, overlap, labels, and fit overview.
4. Add progress, cancellation, and safe output replacement.
5. Implement versioned `.ftbackup` creation.
6. Implement validation, staged restore, and rollback.
7. Build export and settings screens.
8. Add log-folder access and diagnostic bundle generation.

### Phase 6 Exit Gate

- Restoring into a clean installation reproduces database and media content.
- A corrupt backup fails without replacing live data.
- Individual reports paginate correctly.
- Full-tree tile assembly is manually print-reviewed and regression-tested.

## Phase 7: Hardening and Windows Release

### Phase 7 Goals

- Prepare a reliable distributable MVP.

### Phase 7 Work

1. Profile startup, queries, full layout, panning, image cache, export memory, and cancellation.
2. Fix measured bottlenecks.
3. Add database integrity and media orphan checks.
4. Complete keyboard and accessibility behavior.
5. Complete high-DPI, loading, empty, and failure states.
6. Expand headless and visual regression coverage.
7. Test migration upgrades and rollback behavior.
8. Publish self-contained `win-x64` output.
9. Build the Inno Setup installer.
10. Prepare release notes, checksums, dependency licenses, and release runbook.

### Phase 7 Exit Gate

- Clean install, upgrade, uninstall, and recovery tests pass on Windows 10 and 11.
- User data survives normal upgrade and uninstall.
- Release artifacts and checksums are reproducible.
- Backup is prompted before risky upgrade operations.

## 17. Risks and Mitigations

### Pedigree Layout Quality

Risk: A generic graph engine may produce valid but confusing genealogy layouts.

Mitigation: Resolve this in Phase 0, introduce virtual union nodes, isolate the engine behind an adapter, and retain deterministic fixtures and visual snapshots.

### Immature Avalonia Graph Packages

Risk: Graph controls may have unstable APIs or unsuitable interaction models.

Mitigation: Keep package types out of application contracts, pin versions, and own the custom rendering control.

### Database and Filesystem Consistency

Risk: SQLite and image files cannot participate in one atomic transaction.

Mitigation: Stage files, atomically rename, compensate failures, run orphan reconciliation, and include database plus media in backups.

### Destructive Operations and Migrations

Risk: Tree deletion or a failed migration could destroy irreplaceable family data.

Mitigation: Typed confirmation, optional pre-delete backup, automatic pre-migration backup, integrity checks, and rollback restore.

### Large Tree and PDF Memory

Risk: Rendering or exporting 1,000 people with images may block the UI or exhaust memory.

Mitigation: Immutable snapshots, viewport culling, semantic zoom, bounded caches, thumbnail use, tiled export, background execution, and cancellation.

### Misunderstood Login Security

Risk: Users may assume login encrypts their files.

Mitigation: Document that MVP login is an in-app privacy boundary. Treat database and media encryption as a separate future security phase.

## 18. MVP Scope

The MVP includes:

- Self-service local accounts.
- Username and password login.
- One active tree per account.
- Tree creation and deletion.
- Person CRUD.
- Profile images and thumbnails.
- Parent, child, and multiple-spouse relationships.
- Cycle and ownership validation.
- Focused-person interactive visualization.
- Pan, zoom, fit, focus, and automatic layout.
- Individual person PDF reports.
- Tiled full-tree PDF export.
- Backup and restore.
- Local logs and sanitized diagnostic bundles.
- Self-contained Windows x64 installer.

The MVP excludes:

- Password recovery.
- Administrator roles.
- SQLite or image encryption.
- Divorce metadata.
- Adoption and step relationships.
- Partial or approximate dates.
- Multiple trees per user.
- GEDCOM import and export.
- Cloud synchronization or sharing.
- Automatic updates.
- ARM64 builds.
- AI features.
- Timeline visualization.
- Duplicate-person detection.
- Advanced relationship-path queries.
- Full-text search beyond the focus-person picker.

## 19. Future Extension Points

- GEDCOM import and export map external records to application commands rather than writing directly to persistence.
- Multiple trees per user require relaxing the unique `FamilyTrees.UserId` constraint while retaining ownership scoping.
- Search can use SQLite FTS and application query ports.
- Relationship path queries can consume the same compact graph snapshots used by validation.
- Timeline views can use person and event read models without changing relationship storage.
- Duplicate detection can run as a background analysis service over normalized read models.
- Cloud synchronization will require stable revision identifiers, change tracking, conflict resolution, and encrypted transport.
- Family sharing will require a real authorization model rather than reusing local account checks.
- AI-assisted genealogy must be optional and isolated behind a provider interface, with explicit consent before any data leaves the machine.
- Database and media encryption should be designed as a dedicated security phase with an explicit key and recovery strategy.

## 20. Definition of MVP Completion

The MVP is complete when:

1. A user can install and run the application on Windows 10 or 11 without installing .NET.
2. Multiple local users can register and authenticate.
3. Each user can access only their own tree through the application.
4. People and supported relationships can be created, edited, and deleted safely.
5. Complex families with multiple spouses display understandably.
6. A 1,000-person tree remains usable within the agreed performance budget.
7. Individual and tiled full-tree PDFs are readable and reliable.
8. Backup and restore reproduce both database and media content.
9. Database upgrades preserve recoverability through automatic backups.
10. Automated and manual release checks pass on the supported Windows versions.
