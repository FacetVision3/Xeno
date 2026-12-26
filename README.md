Xeno — v1.4.0




🎄 Final Release of the Year! Update v1.4.0 introduces a redesigned execution core, native Luau bytecode signing, and completely overhauled user interfaces.

✨ What's New in v1.4.0


⚙️ Core & Stability

• Native Luau Bytecode Signing: Replaced the legacy attach and execution pipeline with a brand-new signing method.
• Crash Elimination: Fixed execution crashes and resolved long-standing stability issues.
• Faster Injection: Updated the offsets endpoint, significantly reducing attach times.

🎨 Complete UI Overhaul

Xeno now offers two distinct interfaces so you can choose the workflow that fits you best:

Feature	WPF UI (Recommended)	Tauri UI
Previous Name
	Legacy UI	New UI (Electron)
Tech Stack
	Rebuilt modern WPF	Lightweight Tauri 2 framework
Design & UX
	Sleek, clean, and beginner-friendly	Modern layout with fast performance
Exclusive Tools
	Standard stable toolset	Beta features (e.g., Live Output Terminal)

🎨 Complete UI OverhaulЭкспортировать в Таблицы
Special thanks to mxx_xx3 for building both the new Tauri 2 interface and the previous Electron UI.

🚀 Getting Started


Prerequisites

• OS: Windows 10 / Windows 11 (x64)
• Runtime: .NET Desktop Runtime (required for WPF UI) & WebView2 (for Tauri UI)

Quick Launch

1. Download the latest v1.4.0 release archive from the Releases tab.
2. Extract all files into a dedicated folder.
3. Launch either Xeno WPF or Xeno Tauri depending on your preferred UI.
4. Open your game client and click Attach to inject.

⚠️ Disclaimer

This repository and its contents are provided strictly for educational and research purposes. Always comply with the Terms of Service of the software you interact with.
