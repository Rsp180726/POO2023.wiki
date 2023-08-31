##Lista de Requisitos
Este é um documento que enumera todos os requisitos do sistema. Para que o projeto seja considerado concluído, todos esses requisitos devem ser atendidos. No contexto do nosso sistema, alguns requisitos poderiam incluir:
- Permitir que o usuário cadastre produtos.
- Fornecer uma interface para gerenciar o estoque.
- Facilitar o processo de vendas, incluindo a emissão de notas fiscais.
- Gerenciar informações de fornecedores e clientes.
##Diagrama de Casos de Uso
O diagrama de casos de uso ilustra as interações entre os usuários do sistema e o próprio sistema. Os principais atores do sistema são:
Usuários, vendedores, fornecedores. Por exemplo, um caso de uso para nosso sistema poderia ser: "O usuário registrou uma venda".
Os principais casos de uso do sistema são:
    - Cadastro de produtos.
    - Controle de estoque.
    - Sistema de vendas.
    - Cadastro e gerenciamento de fornecedores.
    - Cadastro e gerenciamento de clientes.
    - Relatórios.

##Diagrama de Classes
O diagrama de classes é uma representação visual da estrutura de um sistema de software. Ele ilustra as classes de objetos que compõem o sistema, os relacionamentos entre essas classes e os atributos e métodos de cada classe.

O diagrama de classes a seguir ilustra as classes de objetos que são utilizadas por um sistema de gerenciamento de vendas de hardware.
classDiagram
  class Produto {
    - nome: String
    - descricao: String
    - codigo: String
    - preco: Double
    - categoria: String
   }
  class Fornecedor {
    - nome: String
    - contato: String
    - endereco: String
    - cnpj: String
  }
  class Cliente {
    - nome: String
    - contato: String
    - endereco: String
    - cpf: String
  }
  class Venda {
    - data: LocalDate
    - cliente: Cliente
    - produtos: List<Produto>
    - valorTotal: Double
  }
  class Relatório {
    - tipo: String
    - dados: List<Any>
  }
  Produto "1" *-- "1" Fornecedor
  Produto "1" *-- "1" Cliente
  Venda "1" *-- "1" Cliente
  Venda "1" *-- "0..n" Produto
  Venda "1" *-- "1" Relatório
Explicação das classes
Produto: Representa um produto que está disponível para venda.

Fornecedor: Representa um fornecedor de produtos.

Cliente: Representa um cliente que realiza compras.

Venda: Representa uma venda de um produto.

Relatório: Representa um relatório de vendas.

Relações entre as classes

Um produto é fornecido por um fornecedor.

Um produto é comprado por um cliente.

Uma venda é feita para um cliente.

Uma venda contém vários produtos.

Uma venda gera um relatório.

##Diagrama de Atividades

Este diagrama é semelhante a um fluxograma e é usado para representar o fluxo de atividades ou operações em um sistema. Ele pode mostrar a sequência de atividades, decisões, início e fim de um processo, e como as atividades se inter-relacionam. É útil para representar o fluxo de trabalho ou o processo de negócios.

##Diagrama de Sequência
Este diagrama mostra a interação entre objetos em uma sequência temporal. Ele representa como os objetos se comunicam e em que ordem. É útil para visualizar o fluxo de mensagens e a ordem das operações em cenários específicos.

##Diagrama de Comunicação (anteriormente conhecido como Diagrama de Colaboração)
Este diagrama também mostra a interação entre objetos, mas se concentra mais nas relações e links entre os objetos do que na sequência temporal das mensagens.

##Diagrama de Estados
Representa os estados de um objeto e as transições entre esses estados. É útil para modelar o ciclo de vida de um objeto.

##Diagrama de Componentes
Mostra a organização e as dependências entre componentes em um sistema. Pode ser usado para representar o fluxo de dados entre componentes, especialmente em sistemas orientados a serviços ou arquiteturas baseadas em microserviços.
