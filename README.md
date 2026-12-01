# Atividade individual 2: Mensageria

Infraestrutura de Software · ADS · CESAR School · 2026.2

- Estudante: Pedro Augusto Carvalho Araujo
- Vídeo: não entregue

## Caminho escolhido

Caminho A, ElasticMQ local, com duas diferenças em relação ao PDF:

- **JAR em vez de Docker.** O Docker não estava instalado na máquina. Usei o JAR oficial do ElasticMQ 1.7.1, que roda em Java e oferece a mesma API compatível com o SQS.
- **`127.0.0.1` em vez de `localhost`.** Nesta máquina, o Python tentava `localhost` por IPv6 (`::1`) e a conexão ficava pendurada; o servidor escuta em IPv4.

## Como rodar

Requisitos: Java 17, Python 3.12 e AWS CLI v2. No Windows, use o Git Bash.

1. Baixe o `elasticmq-server-all-1.7.1.jar` em <https://github.com/softwaremill/elasticmq/releases/tag/v1.7.1> e suba a fila (deixe o terminal aberto):

   ```bash
   java -Dnode-address.host=127.0.0.1 -Drest-sqs.bind-hostname=127.0.0.1 -Drest-stats.bind-hostname=127.0.0.1 -jar elasticmq-server-all-1.7.1.jar
   ```

   Com Docker, o equivalente é `docker run --rm -p 9324:9324 softwaremill/elasticmq-native`.

2. Em outro terminal, crie a fila (credenciais falsas; o ElasticMQ aceita qualquer valor):

   ```bash
   export AWS_ACCESS_KEY_ID=x AWS_SECRET_ACCESS_KEY=x AWS_DEFAULT_REGION=us-east-1
   aws sqs create-queue --queue-name guias --attributes VisibilityTimeout=15 --endpoint-url http://127.0.0.1:9324
   ```

3. Instale a dependência e rode:

   ```bash
   python -m venv venv
   source venv/Scripts/activate
   pip install -r requirements.txt
   python consumidor.py      # um terminal; para o segundo teste, dois terminais
   python produtor.py        # outro terminal
   ```

Entre os testes, limpe a fila:

```bash
aws sqs purge-queue --queue-url http://127.0.0.1:9324/000000000000/guias --endpoint-url http://127.0.0.1:9324
```

## Evidências

Os `.txt` são saídas reais das execuções de 01/12/2026. O horário no início de cada linha das saídas do Python foi acrescentado na captura.

| Arquivo | O que mostra |
|---|---|
| `evidencias/01-fila.txt` | ElasticMQ no ar e fila criada com `VisibilityTimeout` 15 |
| `evidencias/02-produtor.txt` | Produtor envia 21 mensagens |
| `evidencias/02-um-consumidor.txt` | 20 guias geradas; a inválida volta a cada 15 s (contador de 1 a 5) |
| `evidencias/03-produtor.txt` | Produtor do teste com dois consumidores |
| `evidencias/03-consumidor-A.txt` | PID 14588: 10 guias (pares) |
| `evidencias/03-consumidor-B.txt` | PID 8696: 10 guias (ímpares) |

Os prints (`print-*.png`) são de uma **segunda execução**, no mesmo dia às 18h31, por isso PIDs e divisão diferem dos `.txt`. As respostas citam a primeira execução (`.txt`). Os prints foram capturados pelo Claude Code, em janelas de terminal com os comandos rodando.

| Arquivo | O que mostra |
|---|---|
| `evidencias/print-01-elasticmq.png` | ElasticMQ no ar e criação da fila |
| `evidencias/print-02-fila-criada.png` | `create-queue` e `VisibilityTimeout` 15 |
| `evidencias/print-03-produtor.png` | 21 mensagens enviadas |
| `evidencias/print-04-um-consumidor-reentrega.png` | 20 guias e a inválida voltando (contador de 1 a 4); 009 saiu antes de 008 e 013 antes de 012 |
| `evidencias/print-05-consumidor-A.png` | PID 17396: 10 guias e a inválida nas tentativas 1 e 3 |
| `evidencias/print-06-consumidor-B.png` | PID 32196: 10 guias e a inválida nas tentativas 2 e 4 |

## Perguntas

**1. Por que o consumidor só apaga a mensagem depois de processar? O que aconteceria se apagasse antes?**

O consumidor só apaga a mensagem no final para ter certeza de que o trabalho foi feito antes de tirá-la da fila. Se ele apagasse antes e o processar() desse erro ou o programa caísse no meio, a mensagem sumiria para sempre e o hospital ficaria sem a guia de transporte.

**2. Com dois consumidores, como as mensagens se dividiram? A ordem foi mantida? O que a documentação do SQS diz?**

Os dois consumidores dividiram a carga meio a meio: o PID 8696 pegou os 10 pedidos ímpares (R-001 a R-019) e o PID 14588 ficou com os 10 pares (R-002 a R-020), enquanto a mensagem inválida foi alternando entre eles (tentativas 1, 2 e 4 no 8696; tentativa 3 no 14588). Cada um seguiu uma ordem crescente internamente, mas como rodaram no mesmo segundo (12:15:40), não dá para cravar a ordem global entre eles. Pela documentação do SQS, filas padrão fazem apenas o melhor esforço (best-effort) para manter a ordem, então não há garantia real — para ordem rígida, teria que ser uma fila FIFO.

**3. A mesma mensagem pode chegar duas vezes. O que isso exige do consumidor? Como torná-lo idempotente?**

Como a fila padrão entrega a mensagem "pelo menos uma vez", o consumidor precisa lidar com repetições sem emitir guias duplicadas caso o sistema caia antes do delete_message. Para tornar o processo idempotente e seguro contra concorrência, podemos usar uma restrição de unicidade (unique constraint) para o requisicaoId no banco de dados: o consumidor tenta registrar o ID de forma atômica antes de gerar a guia e, se o banco acusar que ele já existe, não emite novamente — mas chama o delete_message mesmo assim para tirar a cópia da fila.

**4. Explique o visibility timeout com o que viu na mensagem inválida. Para que serve uma DLQ?**

Dá para ver o visibility timeout na prática nos horários da mensagem inválida (12:14:29, 12:14:44, 12:14:59, 12:15:14 e 12:15:29): como ela falhava e não era apagada, cerca de 15 segundos após cada recebimento ela voltava a ficar visível, fazendo o contador subir de 1 até 5. Sem uma DLQ, ela ficaria repetindo esse ciclo até estourar o prazo de retenção da fila (padrão de 4 dias no SQS); a DLQ serve justamente para desviar essas mensagens problemáticas após um limite de tentativas (maxReceiveCount), liberando a fila principal para análise posterior.

**5. No Rota Vital, qual a diferença entre chamar a emissão de guia diretamente e passar por uma fila?**

Chamando direto (síncrono), o hospital sabe na hora se a guia foi emitida ou se faltou algum dado, mas se o serviço cair por 5 minutos tudo dá erro e 500 pedidos de uma vez podem derrubar o sistema. Usando a fila (assíncrono), ganhamos desacoplamento e absorção de picos — os 500 pedidos ficam aguardando na fila e são processados quando o consumidor voltar (dentro do prazo de retenção, desde que o broker persista os dados, diferente do ElasticMQ em memória que perde se reiniciar) —, mas perde-se a resposta imediata, exigindo consulta posterior de status e tratamento assíncrono para pedidos incompletos.

## Uso de IA

- **Ferramentas:** Claude Code (Anthropic) e Gemini (Google).
- **Finalidade:** leitura do enunciado, montagem dos scripts (baseados no código do PDF), diagnóstico do problema com `localhost`, execução dos testes com captura das saídas e dos prints e redação deste README. Nas perguntas, a IA escreveu um rascunho inicial, explicou o contexto de cada uma e revisou as respostas que enviei; o texto acima é o que enviei. O Gemini foi usado para formatar as respostas, que são minhas.
- **Como validei:** os testes foram executados pelo Claude Code, e as saídas reais estão em `evidencias/`. Escrevi as respostas a partir dessas saídas e corrigi a 3, a 4 e a 5 depois dos apontamentos da revisão.
