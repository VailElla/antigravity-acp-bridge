<p align="center">
  <a href="./README.md">English</a> &nbsp;·&nbsp; <a href="./README.zh-CN.md">简体中文</a> &nbsp;·&nbsp; <a href="./README.zh-TW.md">繁體中文</a> &nbsp;·&nbsp; <a href="./README.ja.md">日本語</a> &nbsp;·&nbsp; <a href="./README.ko.md">한국어</a><br>
  <a href="./README.es.md">Español</a> &nbsp;·&nbsp; <a href="./README.fr.md">Français</a> &nbsp;·&nbsp; <a href="./README.de.md">Deutsch</a> &nbsp;·&nbsp; <a href="./README.ru.md">Русский</a> &nbsp;·&nbsp; <strong>Português</strong>
</p>

# Antigravity ACP bridge

Adaptador local entre um cliente compatível com OpenAI Responses e uma instalação existente de ACP do Google Antigravity. É um projeto independente, não um produto oficial do Google ou da OpenAI. Você fornece o executável upstream, sua própria conta autenticada e um token de ponte gerado localmente; este repositório não contém nenhum executável, credenciais de conta, assinatura ou configuração privada.

```text
Codex / Responses client -> loopback HTTP bridge -> isolated agy ACP -> upstream
                                  |
                                  +-> client-side tool requests (when enabled)
```

A ponte suporta requisições de Respostas streaming e não streaming, uma lista de modelos, chamadas de ferramentas do lado do cliente, deduplicação de imagens e compactação de contexto. Quando o orçamento de texto do ACP é excedido, ele prioriza a primeira tarefa, a mensagem do usuário mais recente e o histórico recente, e marca o conteúdo omitido. Ele rejeita uma mensagem do usuário mais recente de tamanho excessivo em vez de descartá-la silenciosamente. Ele também reconhece uma interrupção específica do ACP e pode tentar novamente uma vez dentro do prazo existente. Para requisições streaming lentas, ele emite eventos `response.in_progress` para manter os clientes compatíveis conectados; esses eventos não garantem progresso na origem.

## Limites de segurança

- O listener HTTP aceita apenas endereços loopback e requer um token bearer para endpoints do modelo. Outros processos com esse token podem usá-lo.
- Uma pin de SHA-512 esperada associa o executável `agy` configurado. Um hash apenas comprova identidade em relação ao digest fornecido; verifique o executável e o digest usando uma fonte confiável **antes** da configuração.
- O runtime ACP é isolado; ferramentas ACP nativas estão desabilitadas, solicitações de permissão são canceladas e atualizações de chamada de ferramenta nativa interrompem a solicitação. Ferramentas do lado do cliente ainda podem rodar com as permissões próprias do cliente.
- Contas, limites de taxa, disponibilidade, acesso regional e uso aceitável são determinados pelo provedor upstream. Este projeto não pode garanti-los.

Consulte [notas de segurança](docs/security.md) e a opcional [SSH e projeto de rede](docs/ssh-and-network.md) antes de ativar o acesso remoto.

## Início rápido

Requisitos: Python 3.9 ou posterior, um executável Antigravity ACP funcionando e uma conexão nativa autorizada. IDs de modelo estão disponíveis apenas se oferecidos pela sua conta upstream. Não são necessários pacotes Python para a ponte.

1. Verifique o binário upstream e obtenha seu SHA-512 esperado de uma fonte confiável. Em seguida, crie um **novo** diretório privado (as rotas existentes nunca são sobrescritas):

   ```sh
   python3 bootstrap.py --agy /path/to/verified/agy \
     --sha512 YOUR_VERIFIED_SHA512 --client-version YOUR_CLIENT_VERSION
   ```

No Windows, execute o comando equivalente no PowerShell usando `py -3` e o caminho para `agy.exe`. Para escolher um novo local, adicione `--root /path/to/new-dir`. O script imprime o caminho da configuração, mas nunca imprime o token gerado.

2. Validar e iniciar a ponte com esse caminho:

   ```sh
   python3 antigravity_acp_bridge.py --config /path/to/new-dir/bridge_config.json --check-only
   python3 antigravity_acp_bridge.py --config /path/to/new-dir/bridge_config.json
   ```

Caminhos de citação que contêm espaços. A URL padrão é `http://127.0.0.1:18045`;    `GET /health` é não autenticado, enquanto `/v1/models` e `/v1/responses`    exigem o token de `auth_token.txt`. Mantenha o diretório de configuração privado.

3. Conecte um cliente Responses usando `http://127.0.0.1:18045/v1` e o token Bearer. Um exemplo isolado do Codex está em [docs/codex.md](docs/codex.md). O auxiliar CC Switch opcional pode modificar dados de provedor locais; revise e faça backup da sua configuração antes de usar seus comandos de ativação.

## Testes

```sh
python3 -B -m unittest -v test_bootstrap.py test_antigravity_acp_bridge.py
```

Os testes usam um executável ACP simulado e um servidor HTTP loopback; não são necessário login upstream. O Windows usa `py -3 -B -m unittest ...`. A proteção de roteador opcional tem um conjunto de testes separado e isolado descrito em seu diretório.

## Limitações

O adaptador é uma implementação de subconjunto, e não a API Responses completa. A disponibilidade do modelo e o comportamento do ACP podem mudar. O histórico de imagens é dedupado dentro de um orçamento de 20 MiB, e as imagens omitidas são marcadas no contexto. O corpo da solicitação é limitado a 64 MiB. O histórico de texto longo é reduzido antes do envio, de modo que um modelo pode precisar de um resumo ou referência de arquivo atualizado para detalhes mais antigos. O cache `previous_response_id` em memória é local ao processo e não sobrevive a reinicialização.

O executável ACP upstream e esta ponte não vêm com garantia de suporte de produção. Revise as alterações, proteja os arquivos locais e use um espaço de trabalho separado antes de integrar com uma instalação existente.
