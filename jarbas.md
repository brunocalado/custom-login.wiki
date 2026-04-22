# Custom Login - Link Curto

> **Antes de começar:** certifique-se de estar com a versão mais recente do Jarbas executando:
> ```bash
> ./jarbas update
> ```

Este comando cria um link curto para a tela de login do módulo custom-login.

**Exemplo:** `https://seudominio.com/login`

---

## Requisito 1 - Domínio Customizado

Este comando só funciona se você tiver configurado um domínio customizado no seu servidor e instalado o Caddy como proxy reverso.

**Se você ainda não fez isso, execute:**

```bash
./jarbas caddy instalar
```

---

## Requisito 2 - Módulo Custom Login

O link curto `/login` só tem efeito visual se o módulo **custom-login** estiver instalado e ativado no seu mundo do Foundry VTT.

- Módulo: [https://github.com/brunocalado/custom-login](https://github.com/brunocalado/custom-login)

---

## Como Usar

| Ação | Comando |
|---|---|
| Ativar o link curto | `./jarbas customlogin ativar` |
| Desativar o link curto | `./jarbas customlogin desativar` |
| Exibir esta ajuda | `./jarbas customlogin ajuda` |