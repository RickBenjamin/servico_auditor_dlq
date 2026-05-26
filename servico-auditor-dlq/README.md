# Serviço Auditor DLQ

## O que esse projeto faz

Esse serviço fica escutando a fila DLQ (Dead Letter Queue) da AWS SQS.
Quando uma mensagem chega lá, ele lê, analisa a quantidade de itens do
pedido, define a prioridade do erro e salva tudo num banco de dados pra
poder ser analisado depois.

A ideia é simples: mensagens que falharam não podem simplesmente sumir.
Alguém precisa saber o que aconteceu, e esse serviço é responsável por
guardar essa informação de forma organizada.

---

## Por que escolhi a Arquitetura em Camadas?

Escolhi a Arquitetura em Camadas porque ela faz muito sentido pra um
serviço como esse, que tem uma responsabilidade bem simples e direta:
pegar mensagem, analisar e salvar.

Essa arquitetura organiza o código em partes separadas, onde cada parte
cuida de uma coisa só. Isso deixa o código mais fácil de entender, de
manter e de modificar no futuro sem quebrar outras partes.

Pensei em usar Hexagonal, mas achei que seria complexidade demais pra
um serviço tão focado. A arquitetura hexagonal faz mais sentido quando
o sistema tem várias entradas e saídas diferentes, o que não é o caso
aqui. O MVC também não faz sentido porque esse serviço não tem tela nem
endpoints REST, a entrada é uma fila de mensagens.

---

## Como organizei as pastas e o que cada uma faz

**`listener/`**
Aqui fica o DlqListener, que é a parte que fica de olho na fila DLQ.
Quando chega uma mensagem, ele captura e manda pra frente. Ele não
sabe nada de regra de negócio, só recebe e repassa.

**`service/`**
Aqui fica o AuditService, que é onde a lógica acontece de verdade.
Ele pega a mensagem, soma todos os itens do pedido e define a
severidade:
- Mais de 100 itens = HIGH
- Entre 50 e 100 itens = MEDIUM
- Menos de 50 itens = LOW

Depois disso ele monta o registro e manda salvar no banco.

**`repository/`**
Aqui fica o AuditRepository, que é quem fala com o banco de dados.
Usei Spring Data JPA, então não precisei escrever SQL, o Spring
cuida disso automaticamente.

**`model/`**
Aqui fica o AuditRecord, que representa o registro que vai ser
salvo no banco. Define os campos: errorId, queueName, payload,
timestamp, status e severity.

**`dto/`**
Aqui fica o OrderMessageDto, que representa o formato da mensagem
que vem da fila. Ele serve pra transformar o JSON recebido em
objeto Java.

**`config/`**
Aqui fica o AppConfig, que configura a conexão com a AWS e registra
o listener pra escutar a fila.

---

## Regra de severidade

| Total de itens | Severidade |
|----------------|------------|
| Maior que 100  | HIGH       |
| Entre 50 e 100 | MEDIUM     |
| Menor que 50   | LOW        |

---

## Tecnologias usadas

- Java 22
- Spring Boot
- Spring Data JPA
- H2 Database
- AWS SQS

---

## Como rodar

1. Coloca suas credenciais AWS no `application.properties`
2. Roda a classe `ServicoAuditorDlqApplication`
3. Acessa o banco em: `http://localhost:8080/h2-console`
    - JDBC URL: `jdbc:h2:mem:auditdb`
    - User: `sa`
    - Password: deixa vazio