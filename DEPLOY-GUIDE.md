# Deploy do Website Knowledge Institute

## Opção 1: Deploy direto na Vercel (mais rápido — 2 minutos)

### Passo 1: Instala a Vercel CLI
```bash
npm install -g vercel
```

### Passo 2: Entra na pasta do website
```bash
cd "Site da Knowledge Institute/website"
```

### Passo 3: Faz deploy
```bash
vercel
```
Segue as instruções:
- Login com a tua conta Vercel
- Confirma o projeto
- Deixa as definições default
- Pronto! Recebes um URL do tipo `https://ki-website-xxx.vercel.app`

### Passo 4: Deploy para produção
```bash
vercel --prod
```

---

## Opção 2: Via GitHub + Vercel (recomendado para atualizações futuras)

### Passo 1: Cria repositório no GitHub
```bash
cd "Site da Knowledge Institute/website"
git init -b main
git add -A
git commit -m "feat: Knowledge Institute website - complete build"
gh repo create knowledge-institute-website --public --source=. --push
```

### Passo 2: Conecta na Vercel
1. Vai a https://vercel.com/new
2. Importa o repositório "knowledge-institute-website"
3. Framework Preset: "Other"
4. Output Directory: deixa vazio (root)
5. Clica "Deploy"

### Passo 3: Domínio personalizado (opcional)
Na dashboard da Vercel → Settings → Domains → Adiciona `knowledgeinstitute.pt`

---

## Estrutura do projeto
```
website/
├── index.html              ← Homepage
├── insider-up.html         ← LP Insider UP (completa)
├── mentoria-ia.html        ← LP Mentoria com IA (completa)
├── academy.html            ← LP Academy (curta)
├── coaching.html           ← LP Coaching Individual (curta)
├── comunica.html           ← LP Comunica para se Destacar (curta)
├── imersoes.html           ← LP Imersões Presenciais (curta)
├── mente-de-ceo.html       ← Teaser "Brevemente"
├── metodologia.html        ← Página Metodologia
├── sobre.html              ← Página Sobre / Quem Somos
├── contactos.html          ← Página Contactos
├── vercel.json             ← Configuração Vercel (rewrites + headers)
├── .gitignore
└── assets/
    ├── css/custom.css      ← Design system completo
    └── js/main.js          ← Interações (menu, scroll, FAQ, forms)
```
