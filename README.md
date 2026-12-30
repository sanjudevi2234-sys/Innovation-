omniforge-studio/
├── android/                                # Native Kotlin + Jetpack Compose Android Client
│   ├── settings.gradle.kts
│   ├── build.gradle.kts                    # AGP 8.5.0, Kotlin 1.9.24
│   └── app/
│       ├── build.gradle.kts                # SDK 26-34, ARM64 + x86_64 NDK ABIs, Compose BOM
│       └── src/main/
│           ├── AndroidManifest.xml
│           └── java/com/omniforge/studio/
│               ├── model/
│               │   └── BlockModels.kt          # PortDirection, PortFlowType, FunctionalBlock, WireConnection, MarketplaceListing
│               ├── compiler/
│               │   └── AstCompilerEngine.kt    # Topological DAG sort, FFI diagnostics, LLVM IR emitter, SHA-256 signer
│               ├── viewmodel/
│               │   └── OmniForgeViewModel.kt   # Unidirectional StateFlow graph & marketplace state
│               └── ui/
│                   └── MainActivity.kt         # 3-tab Compose UI (Node Canvas, AST/LLVM Inspector, P2P Marketplace)
├── simulator/
│   └── omniforge_3d_blueprint_simulator.html   # Standalone 3D WebGL Simulator, 2D Block IDE & BOM Spec
├── docs/
│   ├── ui-layout-mockup.jpg                    # Mobile UI wireframe & screen mockup
│   └── processing-pipeline-diagram.jpg         # End-to-end AST/LLVM/Marketplace architecture diagram
└── README.md
