Projeto: Calculadora de IMC & Hidratação (PWA)

Arquivos:
- index.html  -> Página principal com formulário, histórico (localStorage), exportação para PDF (imprimir) e botão compartilhar.
- manifest.webmanifest -> Manifesto PWA (ícones, tema, nome).
- sw.js -> Service Worker para uso offline.
- icons/icon-192.png, icons/icon-512.png -> Ícones do app.

Como usar (modo simples):
1) Abra o arquivo index.html no navegador. Tudo funciona (exceto instalar PWA completo no Chrome desktop sem servidor).

Como usar (modo PWA completo):
1) Suba a pasta em um servidor (ou use uma extensão de servidor local).
2) Acesse pelo endereço (ex.: http://localhost:8000/index.html).
3) Aparecerá o banner de instalação ou utilize "Adicionar à tela inicial" no celular.
4) O app funciona offline após o primeiro acesso.

Exportar para PDF:
- Clique em "Exportar PDF" (usa janela de impressão). Salve como PDF.

Histórico:
- Botão "Salvar no histórico" guarda as medições (máx. 20). "Apagar histórico" limpa tudo.
