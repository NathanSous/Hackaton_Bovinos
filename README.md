# Hackaton_Bovinos# Bovinu's SmartSense BI

## Equipe
Somos o **Grupo NEW**, formado por **Nathan**, **Werik** e **Eduardo**, estudantes do **3º semestre de Sistemas de Informação**.

Sistema web de **Inteligência Operacional, Visão Computacional e Auditoria de CMV em Tempo Real** desenvolvido para o serviço de almoço a quilo do **Grupo Bovinus (Unidade Augusta)**.

A plataforma integra captura de imagem na balança, análise visual por Inteligência Artificial (**Google Gemini Interactions API**), banco de dados **MySQL** e dashboards interativos de Business Intelligence para transformar cada pesagem em dados acionáveis de custo, margem bruta e reposição de buffet.

---

## 1. Descrição do Problema

No modelo tradicional de restaurante **buffet a quilo**, existe uma distorção estrutural conhecida como **cegueira de CMV (Custo de Mercadoria Vendida)**:

- **Preço único vs. custos drasticamente diferentes:** O cliente paga uma tarifa fixa por quilo (**R$ 79,90/kg**), independentemente dos itens escolhidos. Porém, o custo interno varia em mais de **6x** entre os grupos alimentares — da carne de churrasco (**R$ 58,00/kg**) ao arroz e feijão (**R$ 9,50/kg**).
- **Balanças sem inteligência de composição:** As balanças convencionais (`BAL-01` na entrada e `BAL-02` no salão) registram apenas o peso total em gramas, impedindo saber o que efetivamente saiu de cada cuba ou da churrasqueira.
- **Compressão de margem no horário de pico:** Entre **12h30 e 13h30**, o aumento de pratos com alta concentração de carnes nobres (acima de 40% do prato) derruba a margem bruta para abaixo de 60%, muitas vezes sem que a gerência perceba durante o turno.
- **Gestão retroativa e desconectada:** Desvios de estoque, desperdício, mix real servido e receita complementar de bebidas costumam ser analisados apenas no fechamento mensal, tarde demais para ajustes operacionais no buffet ou na compra de insumos.

---

## 2. Solução Proposta

O **Bovinu's SmartSense BI** resolve esse gargalo acoplando **Visão Computacional** ao fluxo de pesagem, sem criar atrito para o cliente:

1. **Captura na Balança:** No momento da pesagem, a câmera posicionada sobre a balança captura a foto do prato (ou o operador envia uma imagem), vinculando-a ao número da comanda (`BOV-XXXX`), à balança (`BAL-01` ou `BAL-02`) e ao peso exato em gramas.
2. **Análise Visual via IA (Gemini):** A imagem é otimizada no navegador e enviada de forma segura ao backend, que consulta a **Gemini Interactions API**. A IA estima a proporção visual dos **6 grupos alimentares**, informa seu **nível de confiança (0 a 100%)** e classifica o prato em um dos **5 perfis de consumo**.
3. **Auditoria Financeira Instantânea:** O sistema cruza o peso real da balança com os percentuais detectados pela IA e a tabela de custos por quilo, calculando na hora:
   - Receita do prato;
   - Custo real de insumos (CMV);
   - Lucro bruto e Margem Bruta (%);
   - Selo de status de margem (**Alta**, **Moderada** ou **Crítica**).
4. **Painel Gerencial & Módulos Operacionais:** Todos os registros são persistidos em banco **MySQL** e refletidos instantaneamente em 5 telas integradas — incluindo controle dedicado de carnes da churrasqueira, lançamento de bebidas por mesa, carga em lote via Excel e simulador interativo.

---

## 3. Regras de Negócio & Parâmetros Financeiros

Os cálculos espelham a matriz de custos operacional da unidade (`Bovinus_SmartSense_BI_Hackathon.xlsx`):

### Tabela de Preço e Custos por Categoria

| Grupo Alimentar | Identificador | Custo Estimado (R$/kg) | Preço de Venda (R$/kg) |
| :--- | :---: | :---: | :---: |
| **Carne Churrasco** | `carne` | R$ 58,00 | R$ 79,90 |
| **Frango / Peixe** | `frango` | R$ 28,00 | R$ 79,90 |
| **Massas / Lasanha** | `massas` | R$ 18,50 | R$ 79,90 |
| **Guarnições / Fritas** | `guarnicoes` | R$ 16,00 | R$ 79,90 |
| **Saladas / Legumes** | `saladas` | R$ 14,00 | R$ 79,90 |
| **Arroz / Feijão** | `arroz` | R$ 9,50 | R$ 79,90 |

### Fórmulas Aplicadas por Prato

$$\text{Receita} = \frac{\text{Peso (g)}}{1000} \times 79{,}90$$

$$\text{CMV} = \frac{\text{Peso (g)}}{1000} \times \sum_{i=1}^{6} \left(\text{Proporção}_i \times \text{CustoKg}_i\right)$$

$$\text{Margem Bruta (\%)} = \left(1 - \frac{\text{CMV}}{\text{Receita}}\right) \times 100$$

### Classificação de Margem e Perfis de Consumo

- **Status de Margem:**
  - **Margem Crítica (Muita Carne):** `< 60%`
  - **Margem Moderada:** `60%` a `71,9%`
  - **Margem Alta:** `>= 72%`
- **Perfis Classificados pela IA:**
  1. `Carnívoro (Alto Impacto CMV)` (ex.: $\ge 40\%$ de carne)
  2. `Executivo Equilibrado`
  3. `Massas & Churrasco`
  4. `Fit / Low Carb`
  5. `Econômico (Arroz/Feijão)`

---

## 4. Detalhamento dos Módulos Implementados

O sistema conta com **5 módulos web** sob uma identidade visual unificada (tema escuro com acentos em vermelho bordô e dourado da marca Bovinu's) e navegação lateral responsiva:

1. **Dashboard BI (`index.html`)**
   - **Filtros dinâmicos:** Data (carregada automaticamente do MySQL), Faixa Horária (`11:30–15:00` em blocos de 30 min), Balança (`BAL-01` / `BAL-02`), Perfil do Prato e busca textual na tabela.
   - **5 KPIs em tempo real:** Pratos analisados (+ peso médio), Receita estimada (+ ticket médio), CMV (+ custo médio), Margem Bruta Real (+ lucro bruto) e Precisão média da IA (+ alertas de margem crítica).
   - **4 gráficos interativos (Chart.js):**
     - *Mix Real do Prato (%)* — rosca com a composição média;
     - *Volume de Pratos vs. Margem Bruta por Horário* — barras + linha em eixo duplo;
     - *Saída Real do Buffet por Categoria (kg)* — barras horizontais cruzando balança × IA;
     - *Rentabilidade por Perfil de Consumo* — barras empilhadas (Custo vs. Lucro).
   - **Feed em tempo real:** Últimos 50 pratos processados com detalhamento completo.
   - **Importação em lote Excel/CSV (`SheetJS`):** Lê planilhas `.xlsx`, `.xls` ou `.csv` (buscando a aba `Base_IA_Pratos` ou a primeira aba), normaliza datas/horas seriais do Excel e grava em lote no MySQL.
   - **Simulador de Leitura IA (Modal):** Permite injetar manualmente peso e percentuais (validando soma = 100%) para demonstrações e testes dinâmicos.

2. **Balança com IA (`balanca.html`)**
   - Geração automática da próxima comanda sequencial (`BOV-XXXX`) com validação contra duplicidade.
   - Suporte a **câmera ao vivo** via `MediaDevices API` (preferência para câmera traseira em 1280px, via HTTPS) ou **upload de foto**.
   - Redimensionamento client-side via `<canvas>` (máx. 1280px, JPEG 85%) para reduzir latência e consumo de banda.
   - Pré-visualização imediata do perfil, composição percentual normalizada, receita, CMV e selo de margem antes de salvar no banco.

3. **Logs de Pedidos (`pedidos.html`)**
   - Auditoria cronológica (mais recentes primeiro) de todas as pesagens registradas, com filtro por balança (`BAL-01` / `BAL-02`) e contador total de registros.

4. **Controle de Carnes — Churrasqueira (`carnes.html`)**
   - Monitoramento específico do principal ofensor de CMV.
   - KPIs dedicados: total de carne servida (kg), custo total da carne (R$ 58/kg) e quantidade de pratos críticos com **40% ou mais de carne**.
   - Tabela por comanda mostrando `% Carne`, gramas de carne, custo da carne e `% do CMV total` que a carne representou naquele prato.

5. **Bebidas por Mesa (`bebidas.html`)**
   - Lançamento rápido de bebidas vinculadas à comanda e à mesa (ex.: `BOV-0001`, `Coca-Cola Lata`, `Mesa 12`, valor em R$), com totalizador de faturamento e histórico persistido no MySQL.

---

## 5. Arquitetura Técnica, Segurança e Resiliência

### Stack Tecnológica
- **Frontend:** HTML5, CSS3 (`styles.css`), Tailwind CSS (CDN), JavaScript Vanilla (`app.js`), Chart.js e SheetJS (`xlsx`).
- **Backend:** PHP 8+ (`api.php`) com API REST JSON e acesso a dados via **PDO** com *prepared statements*.
- **Banco de Dados:** MySQL (`utf8mb4`).
- **Inteligência Artificial:** Google **Gemini Interactions API** (`/v1beta/interactions`).

### Diferenciais de Engenharia
- **Privacidade by Design (LGPD):** As requisições ao Gemini utilizam `'store' => false`, garantindo que nenhuma foto de prato/cliente seja armazenada nos servidores da IA.
- **Segurança de Credenciais:** A chave da API do Gemini e os dados de conexão do MySQL ficam isolados **fora da pasta pública do Apache**, em `/var/www/bovinos_config.php`, nunca expostos ao frontend.
- **Alta Disponibilidade com Fallback de Modelos:** Em caso de indisponibilidade ou limite de taxa (`HTTP 0, 404, 429, 500, 503`), o backend executa automaticamente retentativas alternando entre 3 modelos configuráveis (`gemini-3.8-flash`, `gemini-4-hydrogen`, `gemini-4-neon`).
- **Integridade de Dados:** A gravação de pratos utiliza transações ACID (`beginTransaction` / `commit` / `rollBack`) com cláusula `ON DUPLICATE KEY UPDATE`, permitindo reimportações de planilhas sem duplicar comandas.

---

## 6. Estrutura de Arquivos

```text
├── api.php          # API REST (rotas: pratos, bebidas, analisar) + integração MySQL e Gemini
├── app.js           # Regras de negócio, cálculos de CMV, câmera, compressão de imagem e módulos
├── index.html       # Dashboard BI principal, gráficos Chart.js, importador Excel e Simulador IA
├── balanca.html     # Interface operacional da balança com câmera/upload e leitura IA
├── pedidos.html     # Logs auditáveis de pedidos por balança
├── carnes.html      # Módulo de controle de carnes da churrasqueira
├── bebidas.html     # Módulo de lançamento e controle de bebidas por mesa
├── styles.css       # Folha de estilos compartilhada (tema escuro e barra lateral responsiva)
└── README.md        # Documentação técnica e funcional do projeto
```

---

## 7. Guia de Instalação e Configuração

### 1. Banco de Dados (MySQL)
Crie o banco de dados e as tabelas `pratos` e `bebidas`:

```sql
CREATE DATABASE IF NOT EXISTS bovinos_smartsense
  CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

USE bovinos_smartsense;

CREATE TABLE pratos (
  id_prato VARCHAR(32) PRIMARY KEY,
  data_hora DATETIME NOT NULL,
  balanca_id VARCHAR(20) NOT NULL,
  perfil_ia VARCHAR(80),
  peso_total_g INT NOT NULL,
  pct_carne DECIMAL(5,4) DEFAULT 0,
  pct_frango DECIMAL(5,4) DEFAULT 0,
  pct_massas DECIMAL(5,4) DEFAULT 0,
  pct_arroz DECIMAL(5,4) DEFAULT 0,
  pct_guarnicoes DECIMAL(5,4) DEFAULT 0,
  pct_saladas DECIMAL(5,4) DEFAULT 0,
  confianca_ia DECIMAL(5,2),
  custo_insumos DECIMAL(10,2) DEFAULT 0,
  receita_prato DECIMAL(10,2) DEFAULT 0,
  status_margem VARCHAR(60)
);

CREATE TABLE bebidas (
  id INT AUTO_INCREMENT PRIMARY KEY,
  data_hora DATETIME NOT NULL,
  comanda VARCHAR(32) NOT NULL,
  bebida VARCHAR(100) NOT NULL,
  mesa VARCHAR(30),
  valor DECIMAL(10,2) NOT NULL
);
```

### 2. Arquivo de Configuração (Fora da Pasta Pública)
Crie o arquivo `/var/www/bovinos_config.php` no servidor com as credenciais:

```php
<?php
return [
    'host' => '127.0.0.1',
    'db'   => 'bovinos_smartsense',
    'user' => 'SEU_USUARIO',
    'pass' => 'SUA_SENHA',
    'gemini_key' => 'SUA_CHAVE_API_GEMINI',
    'gemini_modelos' => ['gemini-3.8-flash', 'gemini-4-hydrogen', 'gemini-4-neon'],
];
```

### 3. Servidor Web & HTTPS
- Publique os arquivos HTML, CSS, JS e `api.php` no servidor Apache/Nginx com PHP 8+ (`pdo_mysql` habilitado).
- **Importante:** Para utilizar o recurso de **câmera ao vivo** em `balanca.html`, acesse o sistema via **`https://`** (ou `localhost`), pois navegadores bloqueiam `navigator.mediaDevices` em conexões HTTP inseguras.

---

## 8. Endpoints da API (`api.php`)

| Método | Rota | Descrição |
| :---: | :--- | :--- |
| `GET` | `api.php?r=pratos` | Lista todos os pratos ordenados cronologicamente |
| `POST` | `api.php?r=pratos` | Insere ou atualiza um ou mais pratos em transação (upsert) |
| `GET` | `api.php?r=bebidas` | Lista todos os lançamentos de bebidas |
| `POST` | `api.php?r=bebidas` | Registra uma nova bebida vinculada à comanda e mesa |
| `POST` | `api.php?r=analisar` | Envia imagem Base64 ao Gemini e retorna JSON com composição, perfil e confiança |
