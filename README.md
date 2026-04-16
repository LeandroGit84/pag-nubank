# 💜 Clone Nubank - Landing Page (Aula Completa)

Este projeto é uma recriação da interface do Nubank com foco em **HTML e CSS moderno**, explorando conceitos fundamentais de layout, organização visual e boas práticas utilizadas no mercado.

Mais do que apenas código, este projeto funciona como um **guia prático de construção de interfaces profissionais**.

---

## 🚀 Tecnologias utilizadas

- HTML5 (estrutura semântica)
- CSS3 (estilização avançada)
- Flexbox (layout)
- Variáveis CSS (padronização de cores)

---

## 🎯 Objetivo do projeto

Construir uma landing page moderna contendo:

- Header fixo com efeito visual
- Seção principal (Hero) com imagem de fundo
- Formulário em destaque
- Seção de serviços
- Destaque de produto (cartão)
- Call To Action (CTA)
- Footer organizado

---

## 🧠 Técnicas e conceitos aplicados

### 🎨 1. Padronização com variáveis CSS

Foi utilizado `:root` para definir cores globais, facilitando manutenção e consistência visual:

```css
:root {
  --purple: #820AD1;
  --white: #FFFFFF;
}

👉 Isso evita repetição e torna o código mais escalável.

🌫️ 2. Efeito Glassmorphism (blur no header)

O header utiliza backdrop-filter para criar um efeito de vidro fosco:

header {
  backdrop-filter: blur(10px);
  -webkit-backdrop-filter: blur(10px);
}

👉 Esse efeito melhora a legibilidade mantendo o fundo visível.

🖼️ 3. Background com overlay (camada escura)

A imagem da seção .hero recebe um degradê por cima usando ::before:

.hero::before {
  background: linear-gradient(to bottom, rgba(0,0,0,0.1), rgba(0,0,0,0.6));
}

👉 Isso melhora o contraste do texto sobre a imagem.

🎯 4. Posicionamento e camadas (z-index)

Aqui entra uma lógica muito importante:

A tela funciona como um “palco em camadas”:

Background (imagem)
Overlay (escurecimento com ::before)
Conteúdo (texto e cards)

👉 O uso de position: relative e z-index garante que o conteúdo fique visível acima das outras camadas.

📐 5. Layout com Flexbox

O Flexbox foi usado para organizar os elementos de forma fluida:

.hero-content {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
}

👉 Permite alinhar texto e card lado a lado com facilidade.

🎴 6. Componentização (reutilização de estilos)

Botões e elementos visuais seguem um padrão reutilizável:

.btn-nubank {
  border-radius: 30px;
  background-color: var(--purple);
}

👉 Isso evita duplicação e mantém consistência no design.

✨ 7. Efeitos visuais e interações

Foram aplicados efeitos para melhorar a experiência do usuário:

Hover com transições suaves
Sombras (box-shadow) para profundidade
Transformações (translateY) para interação

👉 Pequenos detalhes que deixam o layout com aparência profissional.

📂 Estrutura do projeto
📁 projeto
 ├── index.html
 ├── style.css
 └── img/

👉 Separação simples e eficiente entre estrutura e estilo.

📸 Preview do projeto

A interface apresenta:

Visual moderno inspirado no Nubank
Uso predominante de tons roxos
Layout limpo e bem distribuído
Destaque para áreas importantes (CTA e formulário)
⚠️ Observações importantes

Este projeto tem foco educacional, por isso:

Ainda não é totalmente responsivo
Não possui validação de formulário
Pode ser melhorado em acessibilidade
🔥 Melhorias futuras

Possíveis evoluções do projeto:

📱 Responsividade completa (media queries)
⚙️ Integração com JavaScript
🌐 Deploy (Vercel ou Netlify)
🧪 Validação de CPF
♿ Melhorias de acessibilidade
👨‍💻 Autor

Desenvolvido por Leandro Santos

💜 Inspiração

Interface baseada no design do Nubank, com adaptações para fins educacionais.