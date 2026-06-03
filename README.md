# EXPRESS CONSUMO OC — Android Nativo V6 URI Fallback

Versão corrigida para resolver definitivamente o erro `Invalid URI: content://.../tree/...` ao salvar relatórios.

## Correções V6
- Salvamento SAF refeito com `DocumentsContract.createDocument`.
- Removido uso direto de URI de pasta como arquivo.
- Removido modo `openOutputStream(uri, "wt")`, usando modo padrão seguro.
- Fallback automático: se o gerenciador de arquivos recusar a pasta escolhida, salva em `Downloads/ExpressConsumoOC`.
- Mantidas as funções de gerar consumo, conferir OC, PDF de faltantes, PDF de sobras e Excel.

## GitHub Actions
Use a aba Actions e rode o workflow `Build APK Android Nativo - Express Consumo OC`.
