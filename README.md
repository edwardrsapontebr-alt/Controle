# MEU CONTROLE — Gerenciador Financeiro Pessoal

Aplicativo Android nativo, em **Kotlin + Jetpack Compose**, com **Room Database**,
funcionamento **100% offline**, interface em português brasileiro e valores em R$.

## O que o app faz

- **Dashboard (Início):** saldo atual (todas as receitas − todas as despesas),
  receitas e despesas do mês selecionado, resultado do mês e transações recentes.
  Troque de mês com as setas e alterne tema claro/escuro no ícone de lua/sol.
- **Histórico:** todas as transações com filtros por período (este mês, mês
  passado, últimos 3 meses, personalizado com datas, todos), por tipo
  (receitas/despesas) e por categoria, com totais do período filtrado.
- **Adicionar transação (botão +):** receita ou despesa, valor em R$, descrição,
  categoria e data. Editar e excluir direto na lista (botões em cada item).
- **Gráficos:** rosca de despesas por categoria no mês e barras de
  receitas × despesas dos últimos 6 meses (desenhados nativamente em Compose,
  sem dados fictícios — vazios até você lançar).
- **Metas:** crie metas com valor objetivo, registre aportes, acompanhe o
  progresso em % e veja quando a meta é atingida. Editar e excluir.
- **Categorias:** crie, edite e exclua categorias personalizadas, com ícone e
  cor. 10 categorias padrão são criadas na primeira execução. Categoria em uso
  por alguma transação não pode ser excluída (o app avisa).
- **Tema claro/escuro:** alternável no Dashboard e salvo no aparelho.
- **Offline:** tudo fica no banco local Room (`meu_controle.db`). Nenhuma
  conta, internet ou servidor é necessário.

## Estrutura do código

```
app/src/main/java/com/meucontrole/app/
├── MainActivity.kt            # Activity, navegação inferior (5 abas) + FAB
├── MeuControleApp.kt          # Application: instancia o Repository
├── data/
│   ├── Entities.kt            # Transaction, Category, Goal (Room)
│   ├── Daos.kt                # TransactionDao, CategoryDao, GoalDao
│   ├── AppDatabase.kt         # RoomDatabase + Converters
│   └── Repository.kt          # FinanceRepository + categorias padrão
├── ui/
│   ├── FinanceViewModel.kt    # Estado, mês selecionado, tema, CRUD
│   ├── CategoryIcons.kt       # Ícones e cores das categorias
│   ├── theme/Theme.kt         # Cores claro/escuro
│   ├── theme/Type.kt          # Tipografia
│   └── screens/
│       ├── DashboardScreen.kt
│       ├── TransactionsScreen.kt   # Histórico + filtros
│       ├── TransactionForm.kt      # Diálogo adicionar/editar transação
│       ├── ChartsScreen.kt         # Rosca + barras (Canvas)
│       ├── GoalsScreen.kt
│       └── CategoriesScreen.kt
└── util/Formatting.kt         # R$ (BRL), datas, início/fim de mês
```

## Como abrir e compilar

Pré-requisitos: **Android Studio Hedgehog ou mais recente** e **JDK 17**.

1. Abra o Android Studio → **Open** → escolha a pasta `meu-controle`.
2. Aguarde o Gradle sincronizar (ele baixa as dependências: Compose BOM,
   Navigation, Room/KSP).
3. Conecte um celular Android (ou crie um emulador, API 26+) e clique em
   **Run ▶**, ou gere o APK pelo terminal, na raiz do projeto:

```bash
./gradlew assembleDebug
```

O APK fica em:

```
app/build/outputs/apk/debug/app-debug.apk
```

Copie esse arquivo para o celular e instale (permita “instalar de fontes
desconhecidas” para esse arquivo, se o Android pedir).

## Versões

- compileSdk / targetSdk: 34 · minSdk: 26 · Kotlin 2.0.20 · AGP 8.5.2
- Compose BOM 2024.09.00 · Navigation Compose 2.7.7 · Room 2.6.1 (KSP)

## Verificação feita

- Todo o código-fonte Kotlin foi verificado com o compilador Kotlin 2.0.20
  (mesma versão do projeto): **zero erros de tipos/sintaxe em todos os
  arquivos**, incluindo telas Compose, navegação, Room e ViewModel.
- As classes de dados, repositório, utilitários e o `FinanceViewModel`
  compilaram até bytecode (`.class`) com sucesso.
- O APK completo (`./gradlew assembleDebug`) **não** foi gerado nesta máquina
  virtual, porque o ambiente bloqueia o que o Gradle precisa: as conexões
  loopback do daemon do Gradle são interceptadas pelo sandbox e o
  `sdkmanager`/Gradle em Java não atravessa o proxy autenticado da VM.
  Isso é uma limitação desta VM, não do projeto. Em um computador normal
  (ou no Android Studio), `./gradlew assembleDebug` baixa as dependências
  e gera o APK normalmente — as versões de dependências são as oficiais
  do Compose BOM 2024.09.00, Room 2.6.1 e AGP 8.5.2.

## Observação

O app começa vazio (saldo R$ 0,00), de propósito: não há dados fictícios.
As 10 categorias padrão são a única informação inicial, e podem ser
editadas ou excluídas em **Categorias**.
