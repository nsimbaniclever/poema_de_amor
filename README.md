# 💖 Teosera - Poema de Amor com Efeito Parallax

## 📖 Sobre o Projeto

Este é um site de **poesia romântica** dedicado à **Teosera** (esposa do autor), utilizando o mesmo conceito visual do projeto "Moderna Cordel": **backgrounds dinâmicos e fixos** com efeito parallax. Cada estrofe é cuidadosamente posicionada sobre imagens de fundo que permanecem estáticas enquanto o texto rola, criando uma experiência imersiva e emocionante.

---

## 🎨 Características Visuais

### Efeito Parallax em 3 Seções
O projeto utiliza **três imagens de fundo diferentes**, cada uma com efeito de parallax, alternando entre estrofes para criar ritmo visual:

| Seção | ID da Imagem | Efeito | Conteúdo |
|-------|--------------|--------|----------|
| **#imagem1** | `foto1` / `foto2` | Background fixo | Declaração de amor e homenagem à família |
| **#imagem2** | `foto1` / `foto2` | Background fixo | Reflexão sobre beleza e casamento |
| **#imagem3** | `foto1` / `foto2` | Background fixo | A cor única no arco-íris e gratidão a Deus |

### Estrutura Visual
- **Três seções principais** com imagens de fundo distintas
- **Estrofes alternadas** entre `#foto1` e `#foto2` para variação visual
- **Design responsivo** com arquivos CSS separados (tablet, phone, style)
- **Tipografia poética** com versos quebrados para ênfase

---

## 🖼️ Exemplo Visual do Efeito Parallax

| Dispositivo | Visualização |
|-------------|--------------|
| **Desktop** | ![Desktop - Poema de Amor](Images/pc.png) |
| **Mobile** | ![Mobile - Poema de Amor](Images/phone.png) |

> As imagens de fundo permanecem fixas enquanto o poema rola suavemente, criando um efeito cinematográfico.

---

## 📝 Conteúdo do Poema

### Primeira Seção - Declaração de Amor
> *"Teosera, minha princesa, minha mãe —*  
> *amo chamar-te princesa,*  
> *do jeito que um rei cuida da sua realeza."*

### Segunda Seção - Beleza e Casamento
> *"A beleza não é a roupa*  
> *que Deus veste em qualquer pessoa.*  
> *A beleza é o espelho*  
> *que todos podem ver e admirar,*  
> *mas só o seu dono pode tocar."*

### Terceira Seção - A Cor Única no Arco-Íris
> *"Tu tens a única cor*  
> *que falta no arco-íris*  
> *para impedir o sol de aparecer."*

### Final - Gratidão a Deus
> *"Obrigado, Deus,*  
> *por não permitires que o arco-íris*  
> *captasse essa cor.*  
> *Porque senão,*  
> *o mundo inteiro*  
> *ficaria na escuridão."*

---

## 🎯 Significado do Poema

O poema celebra:

- **Amor incondicional** pela esposa Teosera
- **União familiar** (homenagem à mãe e ao avô Nsimbani)
- **Beleza interior e exterior** da amada
- **Gratidão a Deus** pelo presente do amor
- **Ansiedade pelo casamento** ("daqui a alguns meses")
- **Comparações poéticas** com Sócrates, arco-íris e paraíso

---

## 🛠️ Tecnologias Utilizadas

- **HTML5**: Estrutura semântica
- **CSS3**: Estilização com efeitos de parallax
- **Design Responsivo**: 
  - `style.css` (estilos gerais)
  - `tablet.css` (adaptação para tablets)
  - `phone.css` (adaptação para smartphones)

### Efeitos CSS Principais
```css
/* Exemplo do efeito de background fixo */
#imagem1, #imagem2, #imagem3 {
    background-attachment: fixed;
    background-size: cover;
    background-position: center;
}