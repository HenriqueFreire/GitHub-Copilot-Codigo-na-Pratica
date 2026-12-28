# Instalando o GitHub Copilot em IDEs

Resumo prático de como instalar e autenticar o **GitHub Copilot** nas principais IDEs e também via **CLI**.

## Visual Studio Code (VS Code)
1. Abra a aba de **Extensions** (Marketplace).
2. Pesquise por **GitHub Copilot** (e **GitHub Copilot Chat**) e clique em **Install**.
3. Faça login com sua conta do GitHub quando solicitado para autenticar.
4. O ícone do chat fica disponível diretamente na interface do editor.

## Visual Studio
1. No **Visual Studio Installer**, clique em **Modify**.
2. Nas cargas de trabalho (*workloads*, ex.: ASP.NET), marque o componente **GitHub Copilot**.
3. Após concluir a instalação, autentique sua conta do GitHub pelo painel do Copilot na IDE (também é possível gerenciar a assinatura e o status de ativação por lá).

## IDEs JetBrains (ex.: PyCharm, IntelliJ, WebStorm)
1. Baixe o plugin oficial para JetBrains (ou instale via **Settings → Plugins → Install Plugin from Disk** / Marketplace).
2. Autentique clicando no ícone do Copilot na barra lateral e inserindo o *device code* no navegador logado no GitHub.

## Xcode e Neovim (visão geral)
- **Xcode:** instalação via repositório/pacote `.dmg` oficial com permissões de *background item* no macOS.
- **Neovim:** instalação via gerenciador de plugins seguindo a documentação oficial do GitHub Copilot para Vim/Neovim.

## GitHub Copilot na CLI
Com o GitHub CLI (`gh`) instalado e autenticado:
```bash
gh auth login
gh extension install github/gh-copilot
```
Permite usar comandos de explicação e sugestão diretamente no terminal.
