# AI practices

The rules I ask AI coding agents to follow on my projects, in [`AGENTS.md`](AGENTS.md). Anyone may read them and take
them for their own projects.

## Using them

- **In a repository**: do not copy them. Its `AGENTS.md` or `CLAUDE.md` only says, in one line, that it follows
  them, and keeps what is particular to the project:

  ```md
  This project follows the practices of https://github.com/codlab/ai-practices, loaded from the global configuration.
  ```

- **In every Claude Code session**: clone this repository, then import it from `~/.claude/CLAUDE.md`:

  ```sh
  git clone https://github.com/codlab/ai-practices.git ~/projects/ai-practices
  echo '@~/projects/ai-practices/AGENTS.md' >> ~/.claude/CLAUDE.md
  ```

  A `git pull` in the clone brings the new rules to the next sessions.

## License

[MIT](LICENSE): free to use, copy, change and share, keeping the notice.
