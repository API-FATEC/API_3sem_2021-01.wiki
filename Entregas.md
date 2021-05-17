# Entregáveis por Sprint

|   **SPRINT**    |  **DATA DE ENTREGA**  | **O QUE SERÁ ENTREGUE** |
|-----------------|-----------------------|-------------------------|
|  1  |  28/03/2021  | Importação de um arquivo .xls contendo a codelist de um determinado documento, o sistema deverá ler e salvar todos os blocos descritos na planilha. |
|  2  |  18/04/2021  | Edição e criação de uma nova codelist, a edição deverá ser feita utilizando um modelo de tabela seguindo a mesma estruturação da codelist atual, porém de forma dinâmica, sem depender de outras planilhas. |
|  3  |  17/05/2021  | Edição e criação de uma nova revisão, para que o usuário tenha controle sobre as revisões em aberto para um determinado documento. |
|  4  |  05/06/2021  | Geração automática da LEP, criação do FULL e DELTA e gerenciamento automático dos arquivos de determinado documento. |

# Progresso

| **PROGRESSO**   |  **USER STORIES**  |  **ENTREGUE**  |
| --------     |:-------------------|------------------|
| Sprint 1 | <p>Eu como parte do time de publicação, quero uma lista de blocos por documento, porque não posso misturar documentos diferentes e nem posso ter duplicação de blocos nos manuais.</p><p>Eu como parte do time de publicação, preciso que os documentos estejam organizados de acordo com a codelist, pois a codelist é o guia sobre a estruturação dos meus documentos.</p>  | <p>O sistema permite a importação de uma codelist existente (em formato Excel), garantindo que o usuário consiga continuar o seu trabalho da forma que é feita atualmente, sem grandes necessidades de mudanças ou ter o trabalho de inserir novos documentos manualmente no novo sistema</p><p>A importação é feita fornecendo o nome do documento e o part number correspondente e inserindo o arquivo da codelist. O sistema então irá tratar o arquivo, gerar os documentos e seus blocos correspondentes e salvá-los no banco de dados.</p><p> O usuário poderá visualizar os seus documentos em uma estrutura de listas mais confortável e confiável.</p>|
| Sprint 2 | <p>Eu como parte do time de publicação, desejo visualizar um codelist de um documento específico como um todo, para que seja fácil gerenciar quais blocos compõem determinado traço.</p> <p>Eu como parte do time de publicação, desejo editar um codelist de um determinado documento, para que seja possível modificar a estrutura de um documento salvo na aplicação.</p> | <p>O sistema permite a visualização e edição de um codelist.</p> <p>É possível visualizar um codelist no mesmo formato que é feito atualmente, pois isso melhora a adaptação do usuário com o sistema, por causa da maior familiaridade.</p> <p>É possível editar um codelist, alterando quais traços um determinado bloco pertence, adicionar um novo bloco, adicionar um novo traço, editar um bloco já registrado e deletar um bloco existente.</p> |
| Sprint 3  |  |  <p>O sistema consegue criar e fechar revisões para um documento específico, seguindo as regras de negócio para criar revisões</p> |
| Sprint 4  |  |  |