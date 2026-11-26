# Firebase TodoApp (iOS / SwiftUI)

An iOS Todo-List app built with **SwiftUI (iOS 16+, MVVM)**, **Firebase Authentication (Email/Password)**, and **Cloud Firestore**.

## Features
- Email & Password Sign In / Sign Up (`FirebaseAuth`)
- Per-user task storage in Cloud Firestore (`users/{uid}/tasks/{taskId}`)
- Real-time task updates via Firestore snapshot listeners
- Full CRUD: Create, Read, Update (`title`, `description`, `isCompleted`), and Delete
- Unit-tested ViewModels with protocol-based service mocks

## Repository Structure (Codemagic-ready)
```text
.
├── codemagic.yaml              # Codemagic CI/CD workflow (60-minute max_build_duration)
├── project.yml                 # XcodeGen project specification
├── README.md
├── TodoApp/                    # iOS app source & resources
│   ├── App/
│   ├── Models/
│   ├── Resources/
│   │   ├── GoogleService-Info.plist
│   │   └── Info.plist
│   ├── Services/
│   ├── ViewModels/
│   └── Views/
├── TodoAppTests/               # Unit tests
└── firebase/
    └── firestore.rules         # Cloud Firestore security rules
```

## Running on Codemagic
1. Connect your GitHub repository in [Codemagic](https://codemagic.io/).
2. Codemagic automatically detects `codemagic.yaml` in the repository root.
3. The `ios-todoapp` workflow runs on `mac_mini_m2` with:
   - `max_build_duration: 60` (60 minutes per build / remote access session)
   - Automatic `xcodegen generate` from `project.yml`
   - Swift Package Manager dependency resolution (`firebase-ios-sdk`)
   - Unit tests (`TodoAppTests`) and iOS Simulator build (`CODE_SIGNING_ALLOWED=NO`)
4. To use an interactive **60-minute remote session** (SSH/VNC), enable remote access when starting a build in the Codemagic UI. Once connected, the VM remains active until `max_build_duration` (60 minutes) is reached.

## Setup on macOS (Local)
1. Install [XcodeGen](https://github.com/yonaskolb/XcodeGen) if not already installed:
   ```bash
   brew install xcodegen
   ```
2. Generate the Xcode project:
   ```bash
   xcodegen generate
   ```
3. In Firebase Console:
   - Create a project and add an iOS app with bundle ID `com.example.TodoApp` (or update `project.yml`).
   - Download `GoogleService-Info.plist` and replace `TodoApp/Resources/GoogleService-Info.plist`.
   - Enable **Authentication → Sign-in method → Email/Password**.
   - Create a **Cloud Firestore** database and deploy `firebase/firestore.rules`.
4. Open `TodoApp.xcodeproj` in Xcode, wait for Swift Package Manager to resolve `firebase-ios-sdk`, and run on an iOS Simulator.

## Running Unit Tests Locally
```bash
xcodebuild test -project TodoApp.xcodeproj -scheme TodoApp -destination 'platform=iOS Simulator,name=iPhone 15'
```
