Welcome to the fish-shell-prompt wiki!

下载  https://github.com/fish-shell/fish-shell/blob/master/share/functions/__fish_git_prompt.fish 到  ~/.config/fish/functions

在 ~/.config/fish/config.fish 加入
```
#fish_prompt.fish
set normal (set_color normal)
set magenta (set_color magenta)
set yellow (set_color yellow)
set green (set_color green)
set red (set_color red)
set gray (set_color -o black)

# Fish git prompt
set __fish_git_prompt_showdirtystate 'yes'
set __fish_git_prompt_showstashstate 'no'
set __fish_git_prompt_showuntrackedfiles 'yes'
set __fish_git_prompt_showupstream 'informative'
set __fish_git_prompt_show_informative_status 'yes'
set __fish_git_prompt_shorten_branch_len '30'
set __fish_git_prompt_shorten_branch_char_suffix '…'
set __fish_git_prompt_color_branch yellow
set __fish_git_prompt_color_upstream_ahead green
set __fish_git_prompt_color_upstream_behind red

set __fish_git_prompt_char_upstream_ahead (set_color -o red)'↑ '(set_color normal)
set __fish_git_prompt_char_upstream_behind (set_color -o green)'↓ '(set_color normal)
set __fish_git_prompt_char_invalidstate (set_color red)'✖ '(set_color normal)
set __fish_git_prompt_char_dirtystate (set_color -o red)'✚ '(set_color normal)
set __fish_git_prompt_char_stagedstate (set_color yellow)'● '(set_color normal)
set __fish_git_prompt_char_untractedfiles (set_color magenta)'… '(set_color normal)
set __fish_git_prompt_char_cleanstate (set_color green)'✔ '(set_color normal)

function fish_prompt
  test $SSH_TTY
    and printf (set_color red)$USER(set_color brwhite)'@'(set_color yellow)(prompt_hostname)' '
  test "$USER" = 'root'
    and echo (set_color red)"#"

  set last_status $status

  # Main
  echo -n (set_color $fish_color_cwd)(prompt_pwd) (set_color red)'❯'(set_color yellow)'❯'(set_color green)'❯ '(set_color normal)
  echo -n (__fish_git_prompt)' '(set_color normal)
end
```