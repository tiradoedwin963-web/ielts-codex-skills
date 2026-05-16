# IELTS Codex Skills

Unofficial Codex skills for IELTS preparation, written primarily for Chinese-speaking learners.

This repository contains five skills:

| Skill | Purpose |
|---|---|
| `$ielts` | IELTS goal setting, score-route planning, study logs, word review, and routing to training modules |
| `$ielts-listening` | Listening mistake diagnosis, intensive listening review, answer format checks, and synonym tracking |
| `$ielts-writing` | Task 1/Task 2 prompt analysis, band-based feedback, sentence-level diagnosis, and revision comparison |
| `$ielts-reading` | Reading mistake diagnosis, synonym extraction, T/F/NG logic, and passage analysis |
| `$ielts-speaking` | Speaking topic clustering, reusable Part 2 stories, Part 3 follow-up questions, and expression upgrades |

## Install

After publishing this repository to GitHub, install all five skills with the Codex skill installer:

```bash
python "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-installer/scripts/install-skill-from-github.py" \
  --repo <owner>/ielts-codex-skills \
  --path skills/ielts skills/ielts-listening skills/ielts-writing skills/ielts-reading skills/ielts-speaking
```

Restart Codex after installation.

## Initialize A Workspace

The skills store personal learning state in an IELTS workspace. Create a private workspace outside this repository, then copy the templates:

```bash
mkdir -p ~/Documents/IELTS-workspace
cp templates/IELTS用户档案.template.md ~/Documents/IELTS-workspace/IELTS用户档案.md
cp templates/IELTS学习日志.template.md ~/Documents/IELTS-workspace/IELTS学习日志.md
cp "templates/IELTS Word List.template.md" "$HOME/Documents/IELTS-workspace/IELTS Word List.md"
cp templates/IELTS单词复习日志.template.md ~/Documents/IELTS-workspace/IELTS单词复习日志.md
```

When using `$ielts`, either work from that directory or tell Codex the path explicitly.

## Privacy And Materials

Do not commit your real IELTS workspace files, Obsidian vault settings, PDFs, Cambridge IELTS books, question banks, or study logs. The repository intentionally includes only skill instructions and empty templates.

## Disclaimer

This is an unofficial IELTS preparation tool. It is not affiliated with, endorsed by, or sponsored by IELTS, IDP, the British Council, Cambridge University Press & Assessment, or any official IELTS organization.

## License

MIT
