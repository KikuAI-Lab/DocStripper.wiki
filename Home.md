# Welcome to DocStripper Wiki

Welcome to the DocStripper documentation wiki! This wiki contains comprehensive guides, tutorials, and reference materials for using and contributing to DocStripper.

## 📚 Documentation Pages

- **[Installation Guide](Installation)** - How to install and set up DocStripper
- **[Usage Guide](Usage)** - How to use DocStripper web app and CLI tool
- **[API Documentation](API)** - API reference for developers
- **[Contributing Guide](Contributing)** - How to contribute to DocStripper
- **[FAQ](FAQ)** - Frequently asked questions

## 🚀 Quick Links

- **Web Application**: https://kiku-jw.github.io/DocStripper/
- **GitHub Repository**: https://github.com/kiku-jw/DocStripper
- **Issues**: https://github.com/kiku-jw/DocStripper/issues
- **Discussions**: https://github.com/kiku-jw/DocStripper/discussions

## 📖 What is DocStripper?

DocStripper is an AI-powered batch document cleaner that automatically removes noise from text documents. Supports `.txt`, `.docx`, and `.pdf` files in both web and CLI versions:

- **Page numbers** - Lines with only digits (1, 2, 3...), Roman numerals (I, II, III), or letters (A, B, C)
- **Headers/Footers** - Common patterns like "Page X of Y", "Confidential", "DRAFT", "INTERNAL USE ONLY"
- **Repeating Headers/Footers** - Headers/footers that appear on ≥70% of pages (detected automatically)
- **Duplicate lines** - Consecutive identical lines
- **Empty lines** - Whitespace-only lines
- **Punctuation lines** - Lines with only symbols (---, ***, ===) or single bullets (•, *, ·)
- **Hyphenation** - Safe dehyphenation: "auto-\nmatic" → "automatic" (only lowercase continuations)

### Features

- 🤖 **Smart Clean (Beta)** - AI-powered cleaning using on-device LLM
  - Mode-aware: Conservative/Aggressive modes influence LLM prompts
  - Post-processing: Applies dehyphenation, merge lines, and whitespace normalization after LLM processing
- ⚡ **Fast Clean** - Instant rule-based cleaning
- 🛡️ **Conservative Mode** - Safe defaults that preserve lists and tables
- ⚡ **Aggressive Mode** - More aggressive cleaning with merge and whitespace normalization
- 🔒 **100% Private** - All processing happens in your browser
- 🌐 **Web App** - No installation required
- 🖥️ **CLI Tool** - Command-line interface for batch processing
- 📱 **Mobile Responsive** - Optimized for mobile devices

## Getting Started

1. **Try it online**: Visit https://kiku-jw.github.io/DocStripper/
2. **Read the Installation Guide**: [Installation](Installation)
3. **Learn how to use it**: [Usage Guide](Usage)
4. **Check out examples**: See the [Usage Guide](Usage) for examples

## Need Help?

- Check the [FAQ](FAQ) for common questions
- Join [Discussions](https://github.com/kiku-jw/DocStripper/discussions)
- Open an [Issue](https://github.com/kiku-jw/DocStripper/issues) for bugs or feature requests

---

**Made with ❤️ for clean documents**
