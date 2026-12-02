# Pugi workspace guidance

This checkout's instructions apply in standalone clones and linked worktrees. To find Pugi workspace instructions, locate the primary checkout through Git's common directory, then search its ancestors for the unique Pugi marker. Do not treat an arbitrary ancestor `AGENTS.md` as Pugi policy, or assume `../AGENTS.md` from the current worktree is the workspace file: a linked worktree may live under `.worktrees/` or another directory.

Run this from any directory inside the checkout:

```sh
checkout_root=$(git rev-parse --show-toplevel 2>/dev/null || pwd)
git_common_dir=$(git -C "$checkout_root" rev-parse --path-format=absolute --git-common-dir 2>/dev/null ||
  git -C "$checkout_root" rev-parse --git-common-dir 2>/dev/null || true)

if [ -n "$git_common_dir" ]; then
  case "$git_common_dir" in
    /*) ;;
    *) git_common_dir=$(cd "$checkout_root/$git_common_dir" && pwd) ;;
  esac
  main_checkout=$(dirname "$git_common_dir")
else
  main_checkout=$checkout_root
fi

search_dir=$(dirname "$main_checkout")
shared_agents=
while :; do
  if [ -f "$search_dir/AGENTS.md" ] &&
    grep -F '# Pugi workspace instructions' "$search_dir/AGENTS.md" >/dev/null 2>&1; then
    shared_agents="$search_dir/AGENTS.md"
    break
  fi
  parent_dir=$(dirname "$search_dir")
  [ "$parent_dir" = "$search_dir" ] && break
  search_dir=$parent_dir
done

if [ -n "$shared_agents" ]; then
  printf 'Read shared instructions: %s\n' "$shared_agents"
else
  printf '%s\n' "No shared AGENTS.md found; use this repository's instructions."
fi
```

Read the path printed by the command when a shared file is found. The exact `# Pugi workspace instructions` heading is the marker; other ancestor `AGENTS.md` files may belong to unrelated workspaces and are ignored. If no marked shared file is found, follow this repository's instructions and the relevant module guidance. Derive workflow and validation details from current repository files and preserve existing local changes.
