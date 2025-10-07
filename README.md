# Desafio_DIO_Integrando_power


riar instância MySQL no Azure

Acesse o portal da Azure: https://portal.azure.com

Crie um Banco de Dados MySQL:

Escolha um nome para a instância.

Configure o usuário administrador e senha.

Selecione o plano de preços (gratuito ou básico para testes).

Configure Firewall para permitir o IP do seu computador ou Power BI:

Vá em “Conexões de firewall” → Adicione IP de origem.

2️⃣ Conectar ao MySQL na Azure

Via Workbench:

Host: <nome-da-instancia>.mysql.database.azure.com

Porta: 3306

Usuário: <usuario>@<nome-da-instancia>

Senha: <sua-senha>

Via Cloud Shell:

mysql -h <nome-da-instancia>.mysql.database.azure.com -u <usuario> -p

3️⃣ Criar banco de dados e tabelas

Baixe a base de dados do GitHub do curso.

Crie o banco de dados:

CREATE DATABASE company;
USE company;


Crie as tabelas com base no arquivo fornecido (exemplo simplificado):

CREATE TABLE Department (
    dept_id INT PRIMARY KEY,
    dept_name VARCHAR(50),
    location VARCHAR(50),
    manager_ssn CHAR(9)
);

CREATE TABLE Employee (
    emp_ssn CHAR(9) PRIMARY KEY,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    super_ssn CHAR(9),
    dept_id INT,
    salary DOUBLE,
    FOREIGN KEY (dept_id) REFERENCES Department(dept_id),
    FOREIGN KEY (super_ssn) REFERENCES Employee(emp_ssn)
);

CREATE TABLE Project (
    proj_id INT PRIMARY KEY,
    proj_name VARCHAR(50),
    hours DOUBLE
);


Atenção: Ajuste tipos monetários para DOUBLE e valide colunas com nulos.

4️⃣ Transformação de dados no Power BI
Diretrizes de transformação

Verificar cabeçalhos e tipos de dados

Certifique-se de que salary, hours, profit estão como Decimal/Double.

Tratar nulos

super_ssn nulo → gerente.

Se houver departamento sem gerente, preencha com valor fictício ou real, documentando.

Separar colunas complexas

Ex.: Nome completo → combine first_name + last_name em employee_name.

Mesclar tabelas

Employee + Department → inclua o nome do departamento e localização.

Employee + Employee (gerente) → associe os nomes dos gerentes.

Mesclar colunas

Nome + Sobrenome → employee_name.

Departamento + Localização → department_location

Por que apenas mesclar e não atribuir: porque estamos criando uma coluna derivada, não substituindo dados originais.

Agrupar dados

Quantos colaboradores por gerente:

SELECT super_ssn, COUNT(*) AS num_employees
FROM Employee
GROUP BY super_ssn;


Eliminar colunas desnecessárias

Remover IDs duplicados, colunas auxiliares não usadas nos relatórios.

5️⃣ Integração Power BI + MySQL Azure

Abra Power BI Desktop → Obter Dados → MySQL Database.

Insira:

Servidor: <nome-da-instancia>.mysql.database.azure.com

Banco: company

Autenticação: usuário e senha

Transforme os dados usando Power Query:

Aplicar mesclas, tratar nulos, criar colunas derivadas.

Crie visualizações:

Cartões: Total de funcionários, salário médio

Tabelas: Funcionários por departamento

Gráficos: Funcionários por gerente, horas por projeto

6️⃣ Documentar no README.md

Exemplo de conteúdo:

# Projeto Power BI + MySQL Azure

## Descrição
Projeto de integração de dados de uma empresa com MySQL Azure, transformações no Power BI e criação de relatório interativo.

## Etapas
1. Criação de instância MySQL Azure
2. Configuração de firewall e conexão
3. Criação do banco de dados e tabelas
4. Transformação de dados no Power BI:
   - Mescla de Employee + Department
   - Associação de gerentes
   - Combinação de colunas para nome completo e departamento-localização
   - Tratamento de nulos
   - Agrupamentos e exclusão de colunas desnecessárias
5. Criação de visualizações no Power BI

## SQL relevante
Mesclar Employee com Gerentes:
```sql
SELECT e.emp_ssn, CONCAT(e.first_name, ' ', e.last_name) AS employee_name,
       d.dept_name, d.location AS dept_location,
       CONCAT(m.first_name, ' ', m.last_name) AS manager_name
FROM Employee e
LEFT JOIN Employee m ON e.super_ssn = m.emp_ssn
LEFT JOIN Department d ON e.dept_id = d.dept_id;
