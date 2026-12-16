# Atualizar dados do tratamento

No Argow, os dados de um tratamento estão distribuídos em três tabelas. Para saber qual delas abrir, identifique o que você deseja corrigir.

- Se a variável cadastrada para o experimento está incorreta, veja como [substituir uma variável](#alterar-uma-variavel-do-experimento).
- Se a variável está correta, mas o valor atribuído a um tratamento está errado, veja como [corrigir o nível da variável](#corrigir-o-nivel-de-uma-variavel).
- Se a correção é no registro de uma unidade ou subunidade, como o número do sub-bloco, veja como [atualizar a unidade amostral](#atualizar-uma-unidade-amostral).

Os três exemplos são independentes. Se você ainda precisa incluir um tratamento, consulte [Cadastro de um novo tratamento](cadastroTratamentos.md).

## Alterar uma variável do experimento

### 1. Abrir a tabela de variáveis

No menu **Tabelas > Pesquisa > Cadastro Tratamento**, escolha **Cadastro Variaveis Tratamento**.

![Opção Cadastro Variaveis Tratamento no menu do Argow](images/cadastroVarTratamento1.png)

### 2. Identificar a variável

Localize o experimento pela coluna **Exp Id**. Como a tabela também reúne variáveis de medição, confira se a coluna **Tratamento ou Medição** indica **Tratamento**.

Na coluna **Sigla**, localize a variável que deseja substituir. No exemplo, a linha destacada corresponde a **Genótipo**.

![Linha da variável Genótipo com a opção Tratamento na coluna Tratamento ou Medição](images/cadastroVarTratamento_alteracao1.png)

### 3. Selecionar a nova variável e salvar

Clique na seta da célula **Sigla** e escolha a nova variável na lista. No exemplo, **Preparo do solo** substitui **Genótipo**.

A linha fica amarela enquanto a alteração está pendente. Confira a nova variável e clique em **Salvar** (✓) acima da tabela ou pressione **Ctrl+Enter**. Salve a alteração antes de editar outra linha.

![Preparo do solo selecionado na coluna Sigla e botão Salvar destacado](images/cadastroVarTratamento_alteracao2.png)

## Corrigir o nível de uma variável

### 4. Abrir a tabela de tratamentos

No menu **Tabelas > Pesquisa > Cadastro Tratamento**, escolha **Cadastro Tratamento**.

![Opção Cadastro Tratamento selecionada no submenu de mesmo nome](images/cadastroTratamento1.png)

### 5. Localizar o tratamento e a variável

Procure o código do experimento e a sigla do tratamento. Um tratamento pode ocupar várias linhas, uma para cada variável.

No experimento **EXP_PS_001**, o tratamento **G2-M2** aparece em duas linhas. Para corrigir o nível do genótipo, selecione a linha que mostra **Genótipo** na coluna **siglaVariavel**. A outra linha registra a condição de adubação.

![Linha da variável Genótipo destacada para o tratamento G2-M2 do experimento EXP_PS_001](images/cadastroTratamento_alteracao1.png)

### 6. Corrigir o nível e salvar

Na linha selecionada, clique na célula que indica o nível da variável e digite o valor correto. Na imagem abaixo, o novo nível de **Genótipo** é **G5**.

Confira a sigla do tratamento e o novo nível. Clique em **Salvar** (✓) acima da tabela ou pressione **Ctrl+Enter**.

![Nível G5 na linha de Genótipo do tratamento G2-M2 e botão Salvar destacado](images/cadastroTratamento_alteracao2.png)

## Atualizar uma unidade amostral

### 7. Abrir a tabela de unidades amostrais

No menu **Tabelas > Pesquisa > Cadastro Tratamento**, escolha **Cadastro de Unidades Amostrais**.

![Opção Cadastro de Unidades Amostrais no menu do Argow](images/cadastroUnidadeAmostral1.png)

### 8. Identificar a unidade e a subunidade

Na tabela superior, localize o experimento pelo código e confira a coluna **Sigla Unidade Amostral**. Se a unidade aparecer em mais de uma linha, use a coluna **Sigla Sub Unidade** para identificar o registro que deseja corrigir.

No exemplo, a unidade **R1_P3** do experimento **EXP_PS_001** tem duas subunidades. A linha destacada corresponde à subunidade **R1_P3_SP1**, associada ao tratamento **G3-M1**.

![Subunidade R1_P3_SP1 selecionada na tabela superior com o valor 1 na coluna Sub bloco](images/cadastroUnidadeAmostral_alteracao1.png)

### 9. Corrigir o sub-bloco e salvar

Clique na célula da coluna **Sub bloco** e digite o número correto. No exemplo, o valor passa de **1** para **5**.

Clique em **Salvar** (✓) na barra da **tabela superior** ou pressione **Ctrl+Enter**. Depois de salvar, confira se o novo valor aparece na linha da subunidade correta.

![Sub-bloco alterado para 5 na linha R1_P3_SP1 e botão Salvar destacado acima da tabela superior](images/cadastroUnidadeAmostral_alteracao2.png)
