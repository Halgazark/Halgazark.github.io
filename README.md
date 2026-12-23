# Halgazark.github.io

O site de usuário do GitHub Pages (`https://halgazark.github.io/`). Ele existe por causa dos apps da Trilha para Android (os APKs).

- **`.well-known/assetlinks.json`:** confirma que os apps `io.github.halgazark.trilha` (o `trilha.apk`) e `io.github.halgazark.trilha.player` (o `trilha-2.0.apk`) são deste site. Com ele, o Chrome abre o primeiro em tela cheia, sem a barra com o endereço, e o Android pode abrir os links da Trilha nos dois. É uma cópia de [`android/assetlinks.json`](https://github.com/Halgazark/spotify-pessoal-minimalista/blob/main/android/assetlinks.json), do repositório da Trilha.
- **`.nojekyll`:** faz o GitHub Pages publicar a pasta `.well-known`. Sem ele, as pastas que começam com ponto ficam de fora.
- **`index.html`:** leva quem abrir `https://halgazark.github.io/` para a Trilha.

A Trilha fica em [Halgazark/spotify-pessoal-minimalista](https://github.com/Halgazark/spotify-pessoal-minimalista) e abre em [halgazark.github.io/spotify-pessoal-minimalista](https://halgazark.github.io/spotify-pessoal-minimalista/). Este repositório não muda o site dela: cada repositório de projeto continua na própria pasta.

**Cuidados:**

- Não apague nem renomeie a pasta `.well-known` ou o `.nojekyll`. Sem eles, o `trilha.apk` volta a abrir com a barra de endereço.
- Se a chave que assina os APKs mudar, a impressão digital SHA-256 do `assetlinks.json` muda junto, aqui e no repositório da Trilha (`android/LEIA-ME.md`).
- Para conferir a confirmação, abra a [API do Digital Asset Links](https://digitalassetlinks.googleapis.com/v1/assetlinks:check?source.web.site=https://halgazark.github.io&relation=delegate_permission/common.handle_all_urls&target.android_app.package_name=io.github.halgazark.trilha&target.android_app.certificate.sha256_fingerprint=9D:8C:F5:9D:06:69:FD:A8:14:01:6D:65:52:53:12:E9:7F:DB:EC:48:19:8A:55:C9:91:C2:B0:6D:28:D9:F7:B9). A resposta precisa ter `"linked": true`. Para o segundo app, troque o `package_name` por `io.github.halgazark.trilha.player`.
