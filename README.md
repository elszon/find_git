# find_git

`find_git` is a specialized command-line tool for finding Git repositories under
the current directory. Its main goal is to find all Git repositories quickly —
faster than using a general-purpose `find` command for the same task.

It focuses on repository discovery: it walks the directory tree, checks each
directory for a `.git` directory, and stops searching inside a repository once
it finds one. Results are printed as paths relative to the directory where you
run the command.

## Install

Install the latest version with Go:

```sh
go install github.com/elszon/find_git@latest
```

Make sure Go's binary directory (usually `$(go env GOPATH)/bin`) is on your
`PATH`.

## Usage

Run `find_git` from the directory you want to search:

```sh
cd ~/projects
find_git
```

Example output:

```text
app
tools/find_git
archive/old-project
```

The search starts from the current working directory. Repositories whose `.git`
entry is a file, such as Git worktrees, are not included.

## Use with fzf

`find_git` works well with [fzf](https://github.com/junegunn/fzf) for quickly
choosing a repository from your workspace and changing into it.

## Example shell function

Add this function to your shell configuration. Set `WORKSPACE_DIR` to the
directory containing your projects:

```sh
export WORKSPACE_DIR="$HOME/workspaces"

go-to-proj() {
    local repo
    repo="$(cd "$WORKSPACE_DIR" && find_git | fzf --prompt='Git repo> ')" || return
    [[ -n "$repo" ]] || return
    cd -- "$WORKSPACE_DIR/$repo"
}
```

Run `go-to-proj` to select a repository interactively. This requires `fzf` to be
installed and available on your `PATH`.
