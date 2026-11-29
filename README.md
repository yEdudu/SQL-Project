# SQL-Project


# 🛒 Projeto de Banco de Dados Relacional — Mini-mundo: Loja Virtual (E-Commerce)

Repositório dedicado à implementação, povoamento, manipulação e consulta de um banco de dados relacional para o gerenciamento de uma **Loja Virtual (E-Commerce)**. O projeto contempla desde a modelagem lógica e integridade referencial até scripts completos de DML (`INSERT`, `UPDATE`, `DELETE`) e DQL (`SELECT`).

---

## 📋 1. Premissas e Descrição do Mini-mundo

O sistema simula o fluxo operacional básico de uma plataforma de comércio eletrônico, controlando o cadastro de clientes, o catálogo de produtos em estoque e o registro detalhado de vendas.

### Regras de Negócio e Integridade
* **Clientes e Pedidos (`1:N`):** Um cliente pode realizar vários pedidos ao longo do tempo, mas cada pedido pertence a um único cliente.
* **Pedidos e Produtos (`N:N`):** Um pedido pode conter diversos produtos, e um mesmo produto pode constar em múltiplos pedidos. Essa relação é resolvida pela entidade associativa `ITEM_PEDIDO`.
* **Integridade Referencial:** Não é permitida a inserção de pedidos para clientes inexistentes, nem a exclusão de registros pai (`CLIENTE` ou `PEDIDO`) enquanto houver registros dependentes vinculados a eles.

---

## 🗂️ 2. Estrutura do Modelo Lógico

O banco de dados (`ecommerce_minimundo`) é composto por **4 tabelas principais**:

| Tabela | Descrição | Chave Primária (`PK`) | Chaves Estrangeiras (`FK`) | Principais Atributos |
| :--- | :--- | :--- | :--- | :--- |
| **`CLIENTE`** | Dados cadastrais dos compradores | `id_cliente` | *Nenhuma* | `nome`, `cpf` (UNIQUE), `email` (UNIQUE), `data_cadastro` |
| **`PRODUTO`** | Catálogo de itens disponíveis | `id_produto` | *Nenhuma* | `nome_produto`, `preco_unitario`, `estoque` |
| **`PEDIDO`** | Cabeçalho das compras realizadas | `id_pedido` | `id_cliente` $\rightarrow$ `CLIENTE` | `data_pedido`, `valor_total`, `status` |
| **`ITEM_PEDIDO`** | Itens vinculados a cada pedido | `id_item` | `id_pedido` $\rightarrow$ `PEDIDO`<br>`id_produto` $\rightarrow$ `PRODUTO` | `quantidade`, `subtotal` |

---

## ⚙️ 3. Pré-requisitos e Configuração do Ambiente

Para reproduzir e avaliar este projeto localmente, utilize o ambiente abaixo:

* **SGBD:** MySQL Server `8.0` ou superior.
* **Ferramenta de Gerenciamento (GUI):** MySQL Workbench `8.0` (ou cliente compatível como DBeaver).

### Passo a passo de configuração
1. Instale o **MySQL Server** e o **MySQL Workbench** na máquina local.
2. Inicie o serviço do servidor MySQL (`localhost`, porta padrão `3306`).
3. Abra o MySQL Workbench e estabeleça uma conexão local utilizando um usuário com privilégios de criação de *schema* (ex.: `root`).
4. Abra os arquivos `.sql` na ordem indicada na seção seguinte e execute-os utilizando o ícone de raio (`Execute`).

---

## 🚀 4. Ordem de Execução dos Scripts SQL

Para respeitar a hierarquia das chaves primárias e estrangeiras e evitar erros de dependência, os scripts devem ser executados **rigorosamente na seguinte sequência**:

1. **`01_ddl_criacao_estrutura.sql`** *(Criação do Banco e Tabelas)*
   * Cria o *schema* `ecommerce_minimundo` e define todas as tabelas (`CLIENTE`, `PRODUTO`, `PEDIDO`, `ITEM_PEDIDO`), tipos de dados e restrições (`PRIMARY KEY`, `FOREIGN KEY`, `NOT NULL`, `UNIQUE`).
2. **`02_dml_insert_povoamento.sql`** *(Carga Inicial de Dados)*
   * Popula primeiro as entidades independentes (`CLIENTE` e `PRODUTO`) e, em seguida, as entidades dependentes (`PEDIDO` e `ITEM_PEDIDO`), garantindo a consistência referencial.
3. **`03_dql_select_consultas.sql`** *(Consultas Exploratórias e Relatórios)*
   * Executa consultas de validação utilizando `INNER JOIN`, `LEFT JOIN`, `WHERE`, `ORDER BY` e `LIMIT` para auditar pedidos concluídos, itens vendidos, estoque e clientes sem compras.
4. **`04_dml_update_atualizacoes.sql`** *(Atualizações Condicionais)*
   * Realiza alterações pontuais de status de pedido, reajuste de preço/estoque e atualização cadastral, sempre protegidas pela cláusula `WHERE` filtrando pela chave primária.
5. **`05_dml_delete_exclusoes.sql`** *(Exclusões Seguras)*
   * Remove registros obedecendo à ordem inversa da criação (**tabelas filhas antes das tabelas pai**), excluindo itens de pedido antes do pedido cancelado e removendo apenas clientes sem histórico vinculado.

---

## 🛡️ 5. Boas Práticas Aplicadas

* Todos os comandos `UPDATE` e `DELETE` contêm filtros explícitos na cláusula `WHERE` para impedir modificações ou exclusões em massa acidentais.
* Scripts comentados por bloco funcional para facilitar a manutenção e auditoria técnica.

