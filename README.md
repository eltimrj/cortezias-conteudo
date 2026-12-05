# Conteúdo adicional

Este repositório guarda **só binários**: os pacotes de conteúdo adicional que o Cortezias Management baixa por dentro dele, sob
demanda (modelos 3D, texturas e o módulo que desenha a cena). Não tem código-fonte, não tem build e ninguém trabalha nele à
mão: ele é preenchido por um script do repositório do app (`npm run conteudo:publicar`), que valida tudo antes de copiar.

O app só consulta este repositório quando a pessoa pede (abre o gerenciador de Conteúdo, clica em "Verificar" ou roda o comando
`conteudo` do CLI). Nunca ao iniciar nem de tempos em tempos.

## Estrutura

```
catalogo.json                       lista de pacotes: id, versão, nome, tamanho e o caminho do manifesto
<id>/<versao>/manifesto.json        o que há na versão: cada arquivo com tamanho e SHA-256
<id>/<versao>/<arquivos…>           os arquivos do pacote (módulo de entrada, assets/, NOTICE.md)
```

Os endereços são previsíveis: `<base>/catalogo.json`, `<base>/<id>/<versao>/manifesto.json` e
`<base>/<id>/<versao>/<caminho do arquivo>`, em que `<base>` é
`https://raw.githubusercontent.com/eltimrj/cortezias-conteudo/main`.

- **Versões antigas ficam.** Publicar uma versão nova não apaga a anterior. Uma versão publicada é imutável: para mudar
  qualquer byte, sobe-se a versão.
- **`.gitattributes` com `* -text`**: nenhum filtro de fim de linha pode alterar os arquivos, porque o app confere o hash dos
  bytes.

## O que o app confere

Antes de instalar, o app lê o manifesto, valida a forma (ids, caminhos, extensões, limites) e confere o **tamanho** e o
**SHA-256** de cada arquivo enquanto o grava. Só quando todos conferem a versão passa a valer; qualquer divergência apaga o
download e deixa o que já estava instalado como estava. A conexão é sempre `https`, e redirecionamento para fora de `https` é
recusado.

Isso garante que o que está no disco é exatamente o que o manifesto descreve. Quem controla este repositório controla o
manifesto: a confiança é "https + repositório do dono + hash por arquivo". A assinatura do catálogo é um passo futuro.

## Licenças

Cada pacote traz o seu `NOTICE.md` (em `<id>/<versao>/NOTICE.md`) com a origem e a licença de cada modelo e de cada textura.
Só entra material de domínio público (CC0) ou feito pelo próprio autor do pacote. Antes de reutilizar qualquer arquivo daqui,
leia o `NOTICE.md` da versão correspondente.
