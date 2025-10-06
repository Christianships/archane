# Archane

An AI-powered overlay for Arch Linux that instantly tells you what hotkeys to press.

Built with Rust, Hyprland, and Qwen 2.5 Coder running locally via Ollama.

## Description

Archane helps you navigate Arch Linux, Hyprland, Neovim, and answer programming questions without leaving your workflow. Ask "how do I open terminal?" and get "super + enter" instantly.

## Features (In Progress)
- 🎯 Floating translucent overlay UI
- 🤖 Local AI powered by Qwen 2.5 Coder 14B
- 📚 RAG system trained on your config files
- ⚡ Instant hotkey lookup
- 🔒 100% local, no internet required

## Tech Stack
- Rust
- egui_overlay
- Ollama
- Qwen 2.5 Coder 14B

## Status
🚧 Active Development - Building in public
EOF

# Create .gitignore for Rust
cat > .gitignore << 'EOF'
# Rust
/target/
**/*.rs.bk
Cargo.lock

# IDE
.vscode/
.idea/
*.swp
*.swo
*~

# OS
.DS_Store
Thumbs.db
EOF

