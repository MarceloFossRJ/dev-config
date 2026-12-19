# 1. Nerd fonts install. 
´´´
> brew install fontconfig  
> brew install --cask font-jetbrains-mono-nerd-font  
> brew install --cask font-meslo-lg-nerd-font  
> brew install --cask font-noto-nerd-font  
´´´

# 2. Starship install

´´´
brew install starship
´´´

 or

 ´´´
 curl -sS https://starship.rs/install.sh | sh
 ´´´

then, add the following to the end of ~/.zshrc:

´´´
eval "$(starship init zsh)"
´´´

# 3. Configuration
To get started configuring starship, create the following file: ~/.config/starship.toml.

´´´
mkdir -p ~/.config && touch ~/.config/starship.toml
´´´

or simply copy it in there
