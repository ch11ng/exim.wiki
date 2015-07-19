# Configuration
This page assumes you already have EXWM configured according to [this example](https://github.com/ch11ng/exwm/wiki/Configuration-example),
and a proper `default-input-method` is selected in you `~/.emacs`.

## Configure `~/.emacs`
First you need to load EXIM:

```elisp
(add-to-list 'load-path "/path/to/exim/")
(require 'exim)
```

Make sure you have a key to invoke `toggle-input-method`. The simplest way is perhaps:
```elisp
(push ?\C-\\ exwm-input-prefix-keys)
```

Usually it only makes sense to enable EXIM only when you use EXWM:
```elisp
(add-hook 'exwm-init-hook 'exim-start)
```

## Configure `~/.xinitrc`
Prepend the following lines shall be enough:

```shell
export XMODIFIERS=@im=exim
export GTK_IM_MODULE=xim
export QT_IM_MODULE=xim
export CLUTTER_IM_MODULE=xim
```