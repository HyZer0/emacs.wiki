* 以下の設定を~/.emacs に追加
    ```
    (require 'linum)
    (global-linum-mode 1)
    (global-set-key [f6] 'linum-mode)
    (setq linum-format "%4d ") 
    ```