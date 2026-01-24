# 🍝 Panucci Ristorante

<div align="center">
  <img src="assets/images/lasagna-bolognese.jpg" alt="Panucci Ristorante" width="200"/>
  
  **Aplicativo mobile de cardápio digital para o Ristorante Panucci**
  
  [![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev)
  [![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)](https://dart.dev)
</div>

## 📖 Sobre o Projeto

Aplicativo mobile desenvolvido em Flutter que apresenta o cardápio digital do Ristorante Panucci. O app oferece uma interface moderna e intuitiva com navegação por abas, destacando os pratos principais, menu completo e bebidas do restaurante.

**Desenvolvido durante o curso:** *Flutter: aplicando constraints e implementando layouts responsivos* da [Alura](https://www.alura.com.br/) no programa **Santander Imersão Digital - Desenvolvimento Mobile**.

## ✨ Funcionalidades

- 🌟 **Destaques**: Visualização dos pratos em destaque do restaurante com descrições detalhadas
- 🍽️ **Menu**: Cardápio completo com todos os pratos disponíveis
- 🍹 **Bebidas**: Seção dedicada às bebidas do estabelecimento com layout em grade
- 🛒 **Checkout**: Tela de finalização de pedidos com resumo e pagamento
- 📝 **Gestão de Pedidos**: Visualização de itens do pedido com imagens e preços
- 💳 **Métodos de Pagamento**: Seleção de forma de pagamento para finalizar compras
- 📱 **Interface Responsiva**: Layout adaptável a diferentes tamanhos de tela e orientações
- 🔄 **Layouts Adaptativos**: Suporte para orientação portrait e landscape
- 🎨 **Material Design 3**: Interface moderna seguindo as diretrizes do Material Design 3
- 🧭 **Navegação Intuitiva**: Bottom Navigation Bar e Drawer para fácil navegação

## 🛠️ Tecnologias Utilizadas

- **Flutter 3.38.5** - Framework multiplataforma
- **Dart 3.10.4** - Linguagem de programação
- **Material Design 3** - Sistema de design
- **Android Gradle Plugin 8.6.0** - Build system Android
- **Gradle 8.7** - Ferramenta de automação de build
- **Kotlin 2.1.0** - Linguagem para desenvolvimento Android
- **Widgets Customizados** - Componentização e reutilização de código

## 📱 Screenshots

> _Screenshots serão adicionados em breve_

## 🚀 Como Executar o Projeto

### Pré-requisitos

- Flutter SDK instalado ([Guia de instalação](https://docs.flutter.dev/get-started/install))
- Editor de código (VS Code, Android Studio, etc.)
- Emulador ou dispositivo físico para testes

### Passo a Passo

1. **Clone o repositório**
```bash
git clone https://github.com/OYanEnrique/panucci-ristorante-flutter.git
cd panucci-ristorante-flutter
```

2. **Instale as dependências**
```bash
flutter pub get
```

3. **Execute o aplicativo**
```bash
flutter run
```

## 📂 Estrutura do Projeto

```
lib/
├── main.dart                      # Ponto de entrada do app
├── cardapio.dart                  # Dados do cardápio
├── components/                    # Componentes reutilizáveis
│   ├── counter_component.dart     # Contador para quantidade
│   ├── drink_item.dart            # Item de bebida do cardápio
│   ├── food_item.dart             # Item de comida do cardápio
│   ├── highlight_item.dart        # Item em destaque
│   ├── main_drawer.dart           # Menu lateral
│   ├── order_item.dart            # Item do pedido no checkout
│   ├── payment_method.dart        # Seletor de método de pagamento
│   └── payment_total.dart         # Total do pedido
├── screens/                       # Telas do aplicativo
│   ├── checkout.dart              # Tela de finalização do pedido
│   ├── drink_menu.dart            # Menu de bebidas
│   ├── food_menu.dart             # Menu de comidas
│   ├── highlights.dart            # Destaques do restaurante
│   └── home.dart                  # Tela principal com navegação
└── themes/                        # Temas e cores
    └── app_colors.dart
```

## 🎨 Design e Layout

O projeto implementa conceitos de:
- **Constraints** no Flutter
- **CustomScrollView** com Slivers para listas eficientes
- **Grid Layout** para exibição de bebidas
- **Layouts Responsivos** com detecção de orientação (portrait/landscape)
- **MediaQuery** para adaptar layouts a diferentes orientações
- **Floating Action Button** para acesso rápido ao checkout
- **Componentização** para reutilização de código
- **Material Design 3** para uma interface moderna

## 📚 Aprendizados

Este projeto foi desenvolvido com foco em:
- Navegação entre telas com Navigator
- Implementação de Bottom Navigation Bar
- Uso de Drawer para menu lateral
- Aplicação de constraints e layouts responsivos
- CustomScrollView e Slivers para performance
- SliverGrid para layouts em grade adaptativos
- SliverList para listas dinâmicas
- Componentização de elementos de UI (pedidos, pagamentos)
- Detecção e resposta a mudanças de orientação
- Criação de layouts adaptativos para portrait e landscape

## 👨‍💻 Autor

**Yan Enrique**
- GitHub: [@OYanEnrique](https://github.com/OYanEnrique)

## 📄 Licença

Este projeto foi desenvolvido para fins educacionais durante o programa Santander Imersão Digital.

## 🙏 Agradecimentos

- [Alura](https://www.alura.com.br/) - Pela excelente qualidade do curso
- [Santander](https://www.santander.com.br/) - Pelo programa de Imersão Digital
- Comunidade Flutter - Pelo suporte e documentação

---

<div align="center">
  Desenvolvido com 💜 durante a Santander Imersão Digital
</div>
