## ⚠️ Aviso para Mestres usando Cloudflare Tunnel

Se você estiver usando o **cloudflared** para expor o Foundry VTT aos seus jogadores, **não acesse o módulo via `localhost`** nem pelo navegador embutido do Foundry VTT.

Você deve acessar pelo **endereço público gerado pelo cloudflared** — caso contrário, o módulo não consegue detectar a URL correta e vai gerar um link inválido para os jogadores.

**Como fazer corretamente:**

1. Obtenha o endereço gerado pelo cloudflared (ex: `https://zero-housewares-combines-deeply.trycloudflare.com`)
2. Acesse o Foundry VTT por esse endereço no seu navegador
3. O módulo irá então exibir o link correto, como no exemplo abaixo:

```
https://zero-housewares-combines-deeply.trycloudflare.com/modules/custom-login/assets/screens/index.html
```

Esse é o link que você deve compartilhar com seus jogadores.

