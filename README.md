# macOS Dotfiles

These are my personal dotfiles for macOS. They configure `zsh`, `yabai`, and `skhd`.

## Prerequisites

Before you begin, you'll need to install [Homebrew](https://brew.sh/), a package manager for macOS.

You can install the necessary tools using Homebrew:

```bash
brew install zsh
brew install koekeishiya/formulae/yabai
brew install koekeishiya/formulae/skhd
brew install jq
```

## Installation

1.  **Clone the repository:**

    ```bash
    git clone https://github.com/your-username/macos-dot-file.git ~/.dotfiles
    ```

2.  **Set up Zsh:**

    *   Install [Oh My Zsh](https://ohmyz.sh/):

        ```bash
        sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
        ```

    *   Install Zsh plugins:

        ```bash
        git clone https://github.com/zsh-users/zsh-syntax-highlighting.git ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting
        git clone https://github.com/zsh-users/zsh-autosuggestions.git ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions
        ```

    *   Create a symbolic link for the `zshrc` file:

        ```bash
        ln -sf ~/.dotfiles/zshrc ~/.zshrc
        ```

3.  **Set up yabai and skhd:**

    *   Create the configuration directories:

        ```bash
        mkdir -p ~/.config/yabai
        mkdir -p ~/.config/skhd
        ```

    *   Create symbolic links for the configuration files:

        ```bash
        ln -sf ~/.dotfiles/yabai/yabairc ~/.config/yabai/yabairc
        ln -sf ~/.dotfiles/skhd/skhdrc ~/.config/skhd/skhdrc
        ```

4.  **Start the services:**

    Start the `yabai` and `skhd` services:

    ```bash
    brew services start yabai
    brew services start skhd
    ```

## Customization

You can customize the configuration files in the `~/.dotfiles` directory. Your changes will be automatically applied.
