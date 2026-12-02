# Pugi workspace guidance

This checkout's instructions apply in standalone clones and linked worktrees. To find Pugi workspace instructions, locate the primary checkout through Git's common directory, then search its ancestors for the unique Pugi marker. Do not treat an arbitrary ancestor `AGENTS.md` as Pugi policy, or assume `../AGENTS.md` from the current worktree is the workspace file: a linked worktree may live under `.worktrees/` or another directory.

Run this POSIX shell snippet from any directory inside the checkout:

```sh
checkout_root=$(git rev-parse --show-toplevel 2>/dev/null || pwd)
git_common_dir=$(git -C "$checkout_root" rev-parse --path-format=absolute --git-common-dir 2>/dev/null ||
  git -C "$checkout_root" rev-parse --git-common-dir 2>/dev/null || true)

if [ -n "$git_common_dir" ]; then
  case "$git_common_dir" in
    /*) ;;
    *)
      if ! git_common_dir=$(cd "$checkout_root/$git_common_dir" 2>/dev/null && pwd); then
        git_common_dir=
      fi
      ;;
  esac
fi
main_checkout=
if [ -n "$git_common_dir" ]; then
  main_checkout=$(git --git-dir="$git_common_dir" worktree list --porcelain 2>/dev/null |
    sed -n 's/^worktree //p' | sed -n '1p')
fi
primary_checkout_known=false
if [ -n "$main_checkout" ] &&
  { [ -f "$main_checkout/.git" ] || [ -d "$main_checkout/.git" ]; }; then
  primary_checkout_known=true
else
  # With --separate-git-dir, Git may list the metadata directory instead of
  # the primary checkout. The current checkout is only known to be primary
  # when its Git directory is the common directory itself.
  main_checkout=$checkout_root
  current_git_dir=$(git -C "$checkout_root" rev-parse --path-format=absolute --git-dir 2>/dev/null ||
    git -C "$checkout_root" rev-parse --git-dir 2>/dev/null || true)
  case "$current_git_dir" in
    /*) ;;
    "") ;;
    *)
      if ! current_git_dir=$(cd "$checkout_root/$current_git_dir" 2>/dev/null && pwd); then
        current_git_dir=
      fi
      ;;
  esac
  if [ -n "$git_common_dir" ] && [ "$current_git_dir" = "$git_common_dir" ]; then
    primary_checkout_known=true
  fi
fi

search_dir=$(dirname "$main_checkout")
shared_agents=
while :; do
  if [ -f "$search_dir/AGENTS.md" ] &&
    grep -Fx '# Pugi workspace instructions' "$search_dir/AGENTS.md" >/dev/null 2>&1; then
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
  if [ "$primary_checkout_known" = true ]; then
    printf '%s\n' "No marked Pugi workspace found from the primary checkout; use this repository's instructions."
  else
    printf '%s\n' 'Could not identify the primary checkout or a marked Pugi workspace; check the checkout path or environment before assuming standalone.'
  fi
fi
```

Read the path printed by the command when a shared file is found. The exact `# Pugi workspace instructions` heading is the marker; other ancestor `AGENTS.md` files may belong to unrelated workspaces and are ignored. If the primary checkout is identified and no marked Pugi workspace is found, follow this repository's instructions and the relevant module guidance. When using `git clone --separate-git-dir` with a linked checkout outside the Pugi workspace, Git may not expose the primary checkout path in `worktree list`; the command reports that uncertainty instead of treating it as standalone. In that case, check the checkout path or environment for the workspace file. Derive workflow and validation details from current repository files and preserve existing local changes.
