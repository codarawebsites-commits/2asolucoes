# 2A Soluções Agro

Site institucional responsivo para serviços de pulverização agrícola. Informações específicas do perfil Instagram não estavam acessíveis na consulta; por isso, dados não confirmados estão identificados com `[REVISAR]`.

## Abrir localmente

Requer Node.js. No PowerShell, entre nesta pasta e rode:

```powershell
node server.mjs
```

Abra `http://localhost:4173`. Para encerrar, volte ao PowerShell e pressione `Ctrl+C`.

## Personalizar

- Cores: variáveis no início de `styles.css` (`--green`, `--deep`, `--sage`, `--lime`).
- Serviços, textos, endereço e canais: `index.html`.
- WhatsApp já configurado para `5562999582525` em `main.js`; altere esse valor se o contato mudar.
- Confirme escopo de serviço, regiões, culturas atendidas, tecnologia/equipamentos, telefone, e-mail e provas sociais antes da publicação.

O formulário de orçamento e o botão flutuante abrem conversa no WhatsApp. O Instagram aponta para `@2a.solucoes_`.

## Publicar no GitHub Pages

Crie um repositório separado para a 2A. Envie o conteúdo desta pasta para a raiz do repositório, preservando `assets/drone-field.svg`. Em **Settings → Pages**, selecione **Deploy from a branch**, branch `main`, pasta `/ (root)`, e salve. O endereço publicado será `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.
