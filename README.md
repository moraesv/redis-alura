# Redis: Introdução e Exemplos

Redis é um banco de dados em memória, do tipo chave-valor, amplamente utilizado para cache, filas, sessões e aplicações que exigem alta performance. Ele suporta diferentes tipos de dados e operações atômicas, sendo muito utilizado em sistemas distribuídos.

## Principais tipos de dados do Redis

- **String**: Armazena textos ou números.
- **List**: Lista ordenada de strings.
- **Set**: Conjunto não ordenado de strings, sem valores duplicados.
- **Sorted Set (ZSet)**: Lista ordenada de strings, com pontuação (score).
- **Hash**: Estrutura de campo-valor, semelhante a um dicionário.

## Exemplos de uso

### Conectando ao Redis

```bash
# Acesse o container (caso esteja usando Docker)
docker exec -it <nome_do_container> bash

# Acesse o servidor Redis
redis-cli
```

### Strings

```bash
# Armazenar um texto
SET tarefa:1 "Dia 21/09 apresentação para o cliente"
SET tarefa:2 "Dia 22/03 fazer o trabalho de programação"

# Buscar valores
GET tarefa:1
GET tarefa:2

# Listar todas as chaves
KEYS tarefa:*

# Excluir valores
DEL tarefa:1 tarefa:2
```

### Números

```bash
# Armazenar um número
SET contador 45
# Incrementar
INCR contador
# Decrementar
DECR contador
```

### Listas (List)

```bash
# Adicionar itens a uma lista (ordem: último para o primeiro)
LPUSH agenda "Reunião com o chefe"
LPUSH agenda "Ir almoçar"
LPUSH agenda "Ir ao médico"

# Listar itens da lista
LRANGE agenda 0 -1
```

### Conjuntos Ordenados (Sorted Set)

```bash
# Adicionar itens com prioridade (score)
ZADD compromissos 10 "Ir ao médico"
ZADD compromissos 12 "Ir almoçar"
ZADD compromissos 14 "Reunião com o chefe"

# Listar todos os itens ordenados pelo score
ZRANGE compromissos 0 -1 WITHSCORES
```

### Hashes

```bash
# Armazenar campos e valores
HSET dia_27 10 "Ir ao médico" 12 "Ir almoçar" 14 "Reunião com o chefe"

# Listar todos os campos
HKEYS dia_27
# Listar todos os valores
HVALS dia_27
# Buscar valor de um campo específico
HGET dia_27 10
```

### Limpeza
```bash
# Limpa todos os dados
FLUSHDB
```


### Exemplos avançados de uso do SET

O comando `SET` do Redis pode receber opções para controlar quando a chave será criada ou atualizada:

- `NX`: Só define o valor se a chave **não existir**.
- `XX`: Só define o valor se a chave **já existir**.

Veja exemplos práticos:

```text
SET tarefa:001 "Reuniao com a equipe as 10 horas"
OK
SET tarefa:002 "Trabalho de ajustes do projeto as 11 horas"
OK
SET tarefa:002 "Apresentacao do portifolio da empresa"
OK
SET tarefa:001 "Reuniao com a equipe as 10hrs"
OK
GET tarefa:001
"Reuniao com a equipe as 10hrs"
GET tarefa:002
"Apresentacao do portifolio da empresa"

# Usando NX (só cria se não existir)
SET tarefa:002 "Trabalho de ajustes do projeto as 11hrs" NX
(nil)   # Não criou, pois a chave já existe

# Usando XX (só atualiza se já existir)
SET tarefa:002 "Apresentacao do portifolio da empresa" XX
OK      # Atualizou, pois a chave existe
SET tarefa:003 "Apresentacao do portifolio da empresa" XX
(nil)   # Não criou, pois a chave não existe
```

Essas opções são úteis para garantir que você não sobrescreva dados sem querer ou para garantir que só atualize valores já existentes.

---


### Uso avançado dos comandos GET, GETSET, MGET e MSET

Além do uso básico do GET, o Redis oferece comandos para manipulação e consulta de múltiplas chaves e atualização atômica de valores:

- **GET**: Retorna o valor de uma chave. Se a chave não existir, retorna (nil).
- **GETSET**: Define um novo valor para a chave e retorna o valor antigo (útil para operações atômicas).
- **MGET**: Retorna os valores de várias chaves de uma vez. Se alguma chave não existir, retorna (nil) para ela.
- **MSET**: Define múltiplas chaves e valores de uma só vez.

Exemplos comentados:

```text
# Listando todas as chaves
KEYS *
1) "tarefa:001"
2) "tarefa:002"

# Buscando valor de uma chave existente
GET tarefa:001
"Reuniao com a equipe as 10hrs"

# Buscando valor de uma chave inexistente
GET tarefa:003
(nil)

# GETSET: Atualiza o valor e retorna o antigo
GETSET tarefa:001 "Reunicao com a equipe as 10:05Hrs"
"Reuniao com a equipe as 10hrs"   # Valor antigo retornado
GET tarefa:001
"Reunicao com a equipe as 10:05Hrs"   # Novo valor

# Criando nova chave normalmente
SET tarefa:003 "Reunicao com a diretoria as 14:55Hrs"
OK
GET tarefa:003
"Reunicao com a diretoria as 14:55Hrs"

# MGET: Busca múltiplas chaves de uma vez
MGET tarfea:001 tarefa:002 tarefa:003
1) (nil)   # Erro de digitação: 'tarfea:001' não existe
2) "Apresentacao do portifolio da empresa"
3) "Reunicao com a diretoria as 14:55Hrs"

MGET tarefa:001 tarefa:002 tarefa:003
1) "Reunicao com a equipe as 10:05Hrs"
2) "Apresentacao do portifolio da empresa"
3) "Reunicao com a diretoria as 14:55Hrs"

# MSET: Define múltiplas chaves de uma vez
MSET tarefa:004 "Verificacao de emails as 15:15 horas" tarefa:005 "Analise do novo contrato as 16:45 horas""
Invalid argument(s)   # Erro: aspas a mais no final
MSET tarefa:004 "Verificacao de emails as 15:15 horas" tarefa:005 "Analise do novo contrato as 16:45 horas"
OK
MGET tarefa:004 tarefa:005
1) "Verificacao de emails as 15:15 horas"
2) "Analise do novo contrato as 16:45 horas"
```

Esses comandos facilitam operações em lote e atualizações atômicas, tornando o uso do Redis mais eficiente em cenários reais.

### APPEND — adicionar texto a uma String existente

O comando `APPEND` adiciona o conteúdo especificado ao final do valor da chave, tratando o valor como uma string. Se a chave não existir, o Redis cria a chave com o conteúdo fornecido. O comando retorna o novo tamanho (em bytes) do valor armazenado.

Sintaxe:

```
APPEND chave valor
```

Comportamento e pontos importantes:

- Se a chave não existir, `APPEND` cria a chave com o valor fornecido e retorna o comprimento do novo valor.
- Se a chave existir e não for do tipo String, o comando retorna um erro de tipo.
- `APPEND` é atômico: várias chamadas concorrentes não causarão interleaving parcial dos dados.
- Útil para construir strings progressivamente (logs simples, concatenar fragmentos, etc.), mas não é recomendado para valores grandes e dinâmicos em produção — para isso prefira estruturas como listas ou streams.

Exemplos:

```text
# Supondo que a chave 'log' não exista
APPEND log "Início do processamento."
15   # retorna o tamanho da string (número de bytes)
GET log
"Início do processamento."

# Acrescentar mais texto
APPEND log " Mais detalhes..."
31
GET log
"Início do processamento. Mais detalhes..."

# Se a chave existir e não for String (por exemplo, uma lista), ocorrerá erro de tipo
# RPUSH lista "item"  # cria uma lista
# APPEND lista "texto"  # => ERR Operation against a key holding the wrong kind of value
```

Observação: para casos onde você precisa armazenar muitos fragmentos e ler/concatenar com frequência, considere usar `LPUSH`/`RPUSH` + `LRANGE` (listas) ou outras estruturas que se adequem melhor à carga e crescimento de dados.


---

### DEL — remover chaves

O comando `DEL` remove uma ou mais chaves do banco. Ele retorna o número de chaves que foram efetivamente removidas (ou seja, que existiam antes da operação).

Sintaxe:

```
DEL chave [chave ...]
```

Comportamento e pontos importantes:

- `DEL` aceita múltiplas chaves em uma única chamada e retorna a contagem de chaves removidas.
- Se a chave não existir, ela é simplesmente ignorada e não afeta a contagem.
- A operação é síncrona e bloqueante. Para grandes conjuntos de chaves, considere usar `UNLINK` (desassociação assíncrona) para evitar picos de latência.
- Remover chaves libera memória associada aos seus valores e estruturas.

Exemplos:

```text
# Remover uma chave
DEL tarefa:001
1    # retornou 1 -> chave removida

# Remover múltiplas chaves (algumas podem não existir)
DEL tarefa:002 tarefa:003 tarefa:999
2    # apenas duas existiam e foram removidas

# Usar UNLINK para operação não-bloqueante (desassocia os objetos, a liberação real de memória é feita de forma assíncrona)
UNLINK tarefa:004 tarefa:005
2
```

Observação: prefira `UNLINK` quando precisar remover muitas chaves sem impactar a latência do servidor, especialmente em ambientes de produção.

### EXPIREAT — definir expiração baseada em timestamp Unix

O comando `EXPIREAT` define uma expiração para uma chave usando um timestamp Unix (segundos desde 1970-01-01). Quando o timestamp é atingido, a chave é removida automaticamente pelo Redis.

Sintaxe:

```
EXPIREAT chave timestamp
```

Onde `timestamp` é um inteiro representando segundos Unix (por exemplo, saída de `date +%s`).

Comportamento e pontos importantes:

- Se a chave não existir, `EXPIREAT` retorna 0.
- Se a expiração for definida com sucesso, retorna 1.
- Se o timestamp for no passado, a chave será expirada imediatamente.
- Alternativamente, use `EXPIRE chave segundos` para definir o tempo de vida relativo (em segundos).
- `PEXPIREAT` é a versão em milissegundos (aceita timestamps em ms).

Exemplos:

```text
# Definir expiração para daqui a 60 segundos usando EXPIRE (relativo)
EXPIRE tarefa:001 60
1

# Definir expiração usando timestamp Unix (EXPIREAT)
# Obtenha o timestamp atual em um shell: date +%s
# Por exemplo, se agora é 1632135600 e você quer expirar em 60s:
EXPIREAT tarefa:001 1632135660
1

# Se a chave não existir
EXPIREAT tarefa:999 1632135660
0

# Usando PEXPIREAT para milissegundos
PEXPIREAT tarefa:001 1632135660000
1
```

Observação: `EXPIREAT` é útil quando você precisa sincronizar expirações com timestamps externos (por exemplo, dados com validade até uma data específica). Para contagens regressivas simples, `EXPIRE` costuma ser mais conveniente.

---

## Organização e convenção de nomes de chaves

No Redis, é importante adotar uma convenção clara para nomear as chaves, facilitando buscas, manutenção e evitando colisões. A convenção mais comum é separar os componentes do nome por dois-pontos (`:`), formando um padrão como:

```
NAMESPACE:SUBSPACE:IDENTIFICADOR
```

**Exemplo prático:**

```text
SET tarefa:2025-09-21:10_15 "Reuniao com a equipe"
SET tarefa:2025-09-21:11_00 "Apresentacao do portifolio da empresa"
SET tarefa:2025-09-21:14_55 "Reuniao com a diretoria"
SET tarefa:2025-09-21:15_15 "Verificacao de emails"
SET tarefa:2025-09-21:16_45 "Analise do novo contrato"
```

**Boas práticas:**
- Use nomes descritivos e padronizados para facilitar buscas e manutenção.
- Separe os componentes por `:` para criar hierarquias lógicas.
- Evite usar espaços ou caracteres especiais nos nomes das chaves.
- Para datas e horários, prefira formatos ISO ou padronizados (`YYYY-MM-DD:HH_MM`).
- Use identificadores únicos para evitar sobrescrita acidental.

**Buscando chaves por padrão:**
```text
KEYS tarefa:2025-09-21:*
```
Retorna todas as tarefas do dia 21/09/2025.

**Atenção:**
- O comando `KEYS` faz busca completa e pode ser lento em bases grandes. Prefira `SCAN` para produção:
	```text
	SCAN 0 MATCH tarefa:2025-09-21:*
	```
- Considere usar hashes para agrupar dados relacionados:
	```text
	HSET tarefas:2025-09-21 10_15 "Reuniao com a equipe" 11_00 "Apresentacao do portifolio"
	HGET tarefas:2025-09-21 10_15
	```
- Combine convenção de nomes com TTL/expiração para evitar acúmulo de dados obsoletos.

---

## Lidando com caracteres especiais e acentuação

O Redis armazena strings em UTF-8, mas o modo como os dados são exibidos depende do cliente e do ambiente. Caracteres especiais (acentuação, cedilha, etc.) podem aparecer como sequências de bytes (ex: `\xc3\xa3` para "ã") se o terminal ou cliente não estiver configurado para UTF-8.

**Exemplo prático:**

```text
SET tarefa:2025-03-12:10_15 "Reunião com a equipe"
OK
GET tarefa:2025-03-12:10_15
"Reuni\xc3\xa3o com a equipe"   # Exibido como bytes UTF-8
```

**Como exibir corretamente:**
- Garanta que o terminal está usando UTF-8:
	```bash
	export LC_ALL=C.UTF-8
	```
- Use o modo `--raw` do redis-cli para exibir strings decodificadas:
	```bash
	redis-cli --raw GET tarefa:2025-03-12:10_15
	# Saída: Reunião com a equipe
	```
- Você pode iniciar o redis-cli já em modo raw:
	```bash
	redis-cli --raw
	127.0.0.1:6379> GET tarefa:2025-03-12:10_15
	Reunião com a equipe
	```

**Dicas e observações:**
- Sempre use UTF-8 para strings com acentuação ou caracteres especiais.
- Se estiver usando scripts, garanta que o encoding do arquivo é UTF-8.
- Em aplicações, verifique se a biblioteca cliente está configurada para UTF-8.
- O modo padrão do redis-cli mostra bytes escapados para garantir compatibilidade com qualquer terminal.
- O modo `--raw` é ideal para inspeção manual de dados legíveis.





Esses são exemplos básicos para começar a usar o Redis. Consulte a [documentação oficial](https://redis.io/documentation) para mais comandos e detalhes.