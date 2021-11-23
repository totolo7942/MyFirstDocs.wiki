
# local-pc to public access 

## JDK 
* https://adoptium.net/?variant=openjdk11 - not jdk 15 long term support(LTS) not jre(use jlink) - eclipse
* https://docs.aws.amazon.com/corretto/

## ngrok : https://ngrok.com/

* get-started-setup:  https://dashboard.ngrok.com/get-started/setup
1.  unzip /path/to/ngrok.zip
1.  ./ngrok authtoken <access token>
1.  ./ngrok http <forward port>

해당 포트를 실행하게 되면 외부에서 접근할수 있는 http://<hash domain url> 을 통해 접근이 가능함


## localtunnel 
https://github.com/localtunnel/localtunnel

--subdomain request a named subdomain on the localtunnel server (default is random characters)
--local-host proxy to a hostname other than localhost
```
PORT=3000 lt
```

## terminal colorful exa
brew install exa 

font install
```
cd ~/Library/Fonts && curl -fLo "Droid Sans Mono for Powerline Nerd Font Complete.otf" https://github.com/ryanoasis/nerd-fonts/raw/master/patched-fonts/DroidSansMono/complete/Droid%20Sans%20Mono%20Nerd%20Font%20Complete.otf

brew tap homebrew/cask-fonts
brew install --cask font-hack-nerd-font

```

```
if type exa >/dev/null 2>&1; then
  alias ls0='command ls -G'
  alias ll0='ls0 -l'
  alias l0='ls0 -al'
  alias ls='exa'
  alias ll='ls --color-scale -lh'
  alias l='ls --color-scale -lah'
else
  alias ls='ls -G'
fi
```

## git delta
brew install git-delta
* https://github.com/dandavison/delta

vi ~/.gitconfig

```
[pager]
    diff = delta
    log = delta
    reflog = delta
    show = delta

[interactive]
    diffFilter = delta --color-only --features=interactive

[delta]
    features = decorations

[delta "interactive"]
    keep-plus-minus-markers = false

[delta "decorations"]
    commit-decoration-style = blue ol
    commit-style = raw
    file-style = omit
    hunk-header-decoration-style = blue box
    hunk-header-file-style = red
    hunk-header-line-number-style = "#067a00"
    hunk-header-style = file line-number syntax
```

mkdir -p ~/.my-dot-file
```
echo 'if [ -f ~/.my-dot-file/.all_my_rc ]; then
  . ~/.my-dot-file/.all_my_rc
fi' >> ~/.zshrc
```

## language for jvm version management
https://get-coursier.io/

## zshell 
* brew install zsh 
* chsh -s /usr/local/bin/zsh
* sh -c "$(curl -fsSL https://raw.github.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
* (brew tap homebrew/cask-fonts) - brew install font-fira-code
* brew install font-cascadia-code-pl
* brew install font-jetbrains-mono

## grex
정규식 자동으로 만들어주기 👍 
brew install grex

```
$ grex a b c
^[a-c]$
$ grex "this is apple" "this is banana"
^this is (?:banana|apple)$
```


***

# Mongodb Server
* https://cloud.mongodb.com/v2/615f83c736984a1c60c3b897#clusters
* https://cloud.mongodb.com/v2#/org/615f83c621ddbd52cb03fe04/



