Product Catalog App - Navigation & Material UI
Este repositório contém um aplicativo Android de catálogo de produtos desenvolvido para demonstrar o uso de navegação
por abas e componentes de interface modernos do Material Design.

📱 O Projeto
O aplicativo permite que os usuários naveguem por diferentes categorias de produtos através de uma barra de navegação inferior, 
visualizando itens em um layout de cartões (Cards) organizado e intuitivo.

Funcionalidades Principais:
Navegação Categorizada: Uso de BottomNavigationView para alternar entre categorias (Eletrônicos, Roupas, Livros, etc.).

Exibição em Cards: Cada produto apresenta Nome, Preço e Imagem utilizando MaterialCardView.

Interface Dinâmica: Implementação de RecyclerView com GridLayoutManager para uma visualização de catálogo eficiente.

Fragmentos Independentes: Cada categoria é gerenciada por um Fragment separado, garantindo uma navegação fluida.

🛠️ Stack Tecnológica
Linguagem: Kotlin / Java

Android Jetpack:

Navigation Component: Para gerenciar as transações entre os Fragments de categorias.

View Binding: Para interação segura com os componentes de layout.

UI Components:

RecyclerView + ListAdapter.

BottomNavigationView.

Material Design 3.

Carregamento de Imagens: Glide ou Coil.

📂 Estrutura de Navegação
O app utiliza um NavGraph centralizado para definir as rotas:

Home/Eletrônicos: Aba inicial com foco em tecnologia.

Roupas: Catálogo de moda e acessórios.

Livros: Listagem de títulos e editoras.

Mais: Outras categorias ou perfil do usuário.

🚀 Como testar
Clone o repositório:

Bash
git clone https://github.com/seu-usuario/product-catalog-app.git
Abra no Android Studio.

Execute o projeto (Build & Run).
