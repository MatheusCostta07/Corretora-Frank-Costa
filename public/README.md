# Site SeguroFácil - HTML & CSS Puro

Este é um site institucional completo para uma corretora de seguros, desenvolvido usando apenas **HTML e CSS**.

## 📁 Estrutura de Arquivos

```
/public/
├── index.html         # Página inicial (Home)
├── sobre.html         # Página Sobre Nós
├── servicos.html      # Página de Serviços
├── avaliacoes.html    # Página de Avaliações
├── parceiros.html     # Página de Parceiros
├── visao-geral.html   # Página Visão Geral
├── styles.css         # Arquivo CSS principal
└── README.md          # Este arquivo
```

## 🚀 Como Usar

### Opção 1: Visualizar Aqui no Figma Make
O site já está funcionando! Basta navegar pelas páginas.

### Opção 2: Baixar e Usar Localmente
1. Baixe todos os arquivos da pasta `/public/`
2. Abra o arquivo `index.html` no seu navegador
3. Navegue entre as páginas clicando nos links do menu

### Opção 3: Hospedar Online
Você pode hospedar gratuitamente em:
- **Netlify**: Arraste a pasta `/public/` para netlify.com/drop
- **Vercel**: Use o Vercel CLI ou interface web
- **GitHub Pages**: Faça commit dos arquivos e ative GitHub Pages
- **Servidor próprio**: Faça upload via FTP

## ✏️ Como Editar

### Mudar Textos
Abra o arquivo HTML da página desejada e edite diretamente o conteúdo entre as tags.

**Exemplo**: Para mudar o nome da empresa
```html
<!-- Procure por "SeguroFácil" e substitua -->
<h1>SeguroFácil</h1>  →  <h1>Seu Nome Aqui</h1>
```

### Mudar Cores
Abra o arquivo `styles.css` e procure pelas cores principais:

```css
/* Cor azul principal (#2563eb) */
background-color: #2563eb;

/* Para mudar para verde, por exemplo: */
background-color: #059669;
```

**Cores usadas no site:**
- Azul principal: `#2563eb`
- Azul escuro: `#1e40af`
- Verde (WhatsApp): `#25d366`
- Cinza claro: `#f9fafb`

### Mudar Número do WhatsApp
Procure por `5511999999999` em todos os arquivos HTML e substitua pelo seu número:

```html
<!-- Formato: Código do país + DDD + Número (sem espaços) -->
<a href="https://wa.me/5511999999999...">

<!-- Exemplo para número (11) 98765-4321: -->
<a href="https://wa.me/5511987654321...">
```

### Trocar Imagens
As imagens estão usando URLs do Unsplash. Para usar suas próprias imagens:

1. Faça upload das suas imagens para a pasta `/public/`
2. Substitua o `src` da imagem:

```html
<!-- Antes -->
<img src="https://images.unsplash.com/photo-..." alt="...">

<!-- Depois -->
<img src="sua-imagem.jpg" alt="Descrição da imagem">
```

### Adicionar/Remover Páginas
1. Para adicionar: Copie qualquer arquivo `.html`, renomeie e edite o conteúdo
2. Para remover: Delete o arquivo e remova o link do menu em todos os outros arquivos
3. Atualize o menu (tag `<nav>`) em todas as páginas

## 📱 Responsividade

O site é totalmente responsivo e se adapta a:
- 📱 Celulares (320px+)
- 📱 Tablets (768px+)
- 💻 Desktops (1024px+)

## 🎨 Personalização Avançada

### Fontes
Para mudar a fonte, adicione no `<head>` de cada HTML:

```html
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&display=swap" rel="stylesheet">
```

E no CSS:
```css
body {
  font-family: 'Poppins', sans-serif;
}
```

### Animações
O CSS já inclui transições suaves. Para adicionar mais:

```css
.card {
  transition: transform 0.3s, box-shadow 0.3s;
}

.card:hover {
  transform: translateY(-10px);
}
```

## 📞 Informações de Contato a Atualizar

Procure e substitua em todos os arquivos:
- **Telefone**: (11) 9999-9999
- **Email**: contato@segurofacil.com.br
- **Endereço**: Av. Paulista, 1000 - São Paulo, SP
- **WhatsApp**: 5511999999999

## 🔧 Suporte

Para fazer alterações mais complexas, você pode:
1. Usar um editor de código como **VS Code** (recomendado)
2. Usar editores online como **CodePen** ou **JSFiddle**
3. Contratar um desenvolvedor web

## 📄 Licença

Este código é livre para você usar e modificar como quiser!

---

**Desenvolvido com ❤️ usando HTML e CSS puro**
