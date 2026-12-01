# Checkmat SJP — Jiu-Jitsu Team

Site da **Checkmat SJP**, equipe de Jiu-Jitsu do **Prof. Leandro Japa** em São José dos Pinhais – PR.

Site estático (HTML, CSS e JavaScript puros), pronto para o **GitHub Pages**.

## Publicar no GitHub Pages
1. No repositório, abra **Settings → Pages**.
2. Em **Build and deployment → Source**, escolha **Deploy from a branch**.
3. Em **Branch**, selecione `main` e a pasta `/ (root)` e clique em **Save**.
4. Em 1 a 2 minutos o site fica no ar em `https://<usuario>.github.io/<repositorio>/`.

## Contato
- **WhatsApp (Mestre Japa):** +55 41 99976-6868
- **Instagram:** [@checkmatsaojosedospinhais](https://instagram.com/checkmatsaojosedospinhais)

## Pré-lançamento da nova sede
A pasta [`inauguracao/`](inauguracao/) é o site de pré-lançamento da sede própria (R. Rafael Puchetti, 70 – Jardim Itália), com visual próprio (tema claro): relógio de xadrez com contagem regressiva para **13/02/2027 às 9h**, vantagens da pré-matrícula, tabuleiro interativo com as 6 etapas da luta, turmas, mapa, professor e formulário que envia os dados pelo WhatsApp.

- Endereço publicado: `https://<usuario>.github.io/<repositorio>/inauguracao/`
- Fotos da obra: os três quadros da seção “A nova sede” estão reservados. Envie as fotos para colocá-las no lugar (sem foto, a página não pede arquivo inexistente).

## Páginas legais
- [`privacidade/`](privacidade/) — Política de privacidade (LGPD). Contato: checkmatsjp@gmail.com.
- [`termos/`](termos/) — Termos de uso: matrícula, pré-matrícula, cancelamento, reembolso (CDC) e foro de São José dos Pinhais – PR.
- Os links ficam no rodapé de todas as páginas.

## Antes de divulgar
- **Fotos de modelo:** os arquivos `foto-checkmat-1` a `foto-checkmat-8` são provisórios. Substitua por fotos da equipe mantendo os mesmos nomes.
- **Vídeos:** envie `video-1.mp4` a `video-4.mp4` (verticais, curtos). No `index.html`, cada vídeo está como `data-src="video-N.mp4"` para não gerar erro 404 enquanto o arquivo não existe; ao subir o vídeo, troque `data-src` por `src`.
- **Grade de horários:** é ilustrativa. Atualize com os horários reais.

## Arquivos
| Arquivo | Uso |
|---|---|
| `index.html` | Página completa (estilos e scripts embutidos) |
| `professor-leandro-japa-480/800/1066.webp` | Foto do professor no topo (tamanho certo para cada tela) |
| `professor-leandro-japa.jpg` | Foto do professor (bio, galeria e compartilhamento) |
| `fonts/inter-latin-var.woff2` | Fonte Inter servida pelo próprio site (licença em `fonts/LICENSE-Inter.txt`) |
| `logo-checkmat-icone.png` | Logo (menu, ícone da aba, selo, rodapé) |
| `foto-checkmat-*.webp/.jpg` | Fotos de modelo da galeria e capas dos vídeos |
| `lenis.min.js` | Rolagem suave |
