# Repositorio apt de Nel OS

Solo paquetes `.deb` e índices firmados. El código fuente está en otro repositorio.

```sh
sudo curl -fsSL https://nel99.github.io/nel-apt/nel-archive-keyring.gpg -o /usr/share/keyrings/nel-archive-keyring.gpg
sudo tee /etc/apt/sources.list.d/nel.sources >/dev/null <<'X'
Types: deb
URIs: https://nel99.github.io/nel-apt
Suites: trixie
Components: main
Signed-By: /usr/share/keyrings/nel-archive-keyring.gpg
X
sudo apt update
```

Huella de la clave de firma: `A6B6 FDD1 C868 AE09 5945  D6BC 4DB4 FDE3 D78C 6B02`
