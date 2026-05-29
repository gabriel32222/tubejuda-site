# 📢 Guia de Anúncios - TUBEJUDA.com.com

## Estrutura de Espaços para Anúncios

O site TUBEJUDA.com.com foi estruturado com **2 espaços estratégicos para anúncios**:

### 1. **Anúncio Superior (Topo)**
- **Localização**: Acima da navegação
- **Visibilidade**: Máxima - primeira coisa que o usuário vê
- **Ideal para**: Banners principais, promoções, anúncios de alta prioridade
- **Dimensões recomendadas**: 
  - Desktop: 728x90px (Leaderboard)
  - Mobile: 320x50px (Mobile Banner)

### 2. **Anúncio Inferior (Rodapé)**
- **Localização**: Abaixo do footer
- **Visibilidade**: Alta - usuário vê ao final da página
- **Ideal para**: Anúncios secundários, call-to-action, cross-promotions
- **Dimensões recomendadas**:
  - Desktop: 728x90px (Leaderboard)
  - Mobile: 320x50px (Mobile Banner)

## Como Customizar os Espaços

### Opção 1: Adicionar Conteúdo Customizado

Edite o arquivo `Layout.tsx` e substitua os componentes `AdSpace`:

```tsx
<AdSpace position="top">
  <img src="seu-anuncio.jpg" alt="Anúncio" className="w-full h-auto" />
</AdSpace>
```

### Opção 2: Integrar com Serviços de Publicidade

#### Google AdSense
```tsx
<AdSpace position="top">
  <script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js"></script>
  <ins className="adsbygoogle" data-ad-client="ca-pub-xxxxxxxxxxxxxxxx" data-ad-slot="xxxxxxxxxx"></ins>
</AdSpace>
```

#### Outras Plataformas (Propeller Ads, Mediavine, etc.)
Adicione o código de embed fornecido pela plataforma dentro do componente `AdSpace`.

### Opção 3: Criar Componentes Customizados

Crie um novo componente em `src/components/CustomAd.tsx`:

```tsx
export default function CustomAd() {
  return (
    <div className="w-full bg-gradient-to-r from-purple-600 to-purple-700 p-4 text-center">
      <h3 className="text-white font-bold">Seu Anúncio Aqui</h3>
      <p className="text-purple-100 text-sm">Clique para saber mais</p>
    </div>
  );
}
```

Depois use em `Layout.tsx`:
```tsx
<AdSpace position="top">
  <CustomAd />
</AdSpace>
```

## Componente AdSpace

O componente `AdSpace` está localizado em `src/components/AdSpace.tsx` e aceita:

- **position**: `"top"` ou `"bottom"`
- **children**: Conteúdo customizado (opcional)

Se nenhum conteúdo for fornecido, exibe um placeholder padrão.

## Monetização Recomendada

Para maximizar ganhos com o TUBEJUDA.com.com:

1. **Google AdSense** - Mais fácil de configurar
2. **Mediavine** - Melhor CPM (requer 25k+ pageviews/mês)
3. **Propeller Ads** - Boa alternativa
4. **Anúncios Diretos** - Negocie com marcas relacionadas

## Dicas para Melhor Performance

✅ **Faça:**
- Teste diferentes tamanhos de anúncios
- Monitore o tempo de carregamento
- Use anúncios responsivos
- Alterne entre tipos de anúncios

❌ **Evite:**
- Muitos anúncios na mesma página
- Anúncios que cobrem conteúdo importante
- Autoplay de vídeos nos anúncios
- Redirecionamentos agressivos

## Próximos Passos

1. Escolha sua plataforma de publicidade
2. Obtenha o código de embed
3. Customize o componente `AdSpace` ou `Layout.tsx`
4. Teste em diferentes dispositivos
5. Monitore os ganhos e otimize

---

**Boa sorte com sua monetização! 💰**
