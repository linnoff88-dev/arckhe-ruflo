[![arckhe-ruflo — ARCKHÉ AI](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-ruflo/)

# Curso Ruflo

Curso completo sobre [Ruflo (claude-flow v3.6)](https://github.com/ruvnet/claude-flow) — orquestração de agentes multi-IA com Claude Code.

**Acesse o curso:** [https://linnoff88-dev.github.io/arckhe-ruflo/](https://linnoff88-dev.github.io/arckhe-ruflo/)

## Estrutura

3 trilhas progressivas, 21 módulos, 126 tópicos, ~45h de conteúdo.

| Trilha | Foco | Carga | Módulos |
|--------|------|-------|---------|
| [Fundamentos](curso/trilha1/index.html) | O quê, por quê e como Ruflo funciona | ~10h | 6 |
| [Uso Prático](curso/trilha2/index.html) | Workflows reais no dia a dia | ~15h | 7 |
| [Avançado](curso/trilha3/index.html) | Estender e operar em produção | ~20h | 8 |

## Como rodar localmente

```bash
git clone https://github.com/linnoff88-dev/arckhe-ruflo.git
cd ruflo
python3 -m http.server 8000
# Abrir http://localhost:8000
```

## Ativar GitHub Pages

1. Vá em **Settings** → **Pages**
2. Em **Source**, selecione **Deploy from a branch**
3. Escolha branch **main** e pasta **/ (root)**
4. Salve. O site fica disponível em `https://linnoff88-dev.github.io/arckhe-ruflo/ em ~1 minuto.

## Conteúdo

### Trilha 1 — Fundamentos
1. O que é Ruflo?
2. Arquitetura em Camadas
3. Agentes & Topologias
4. Memória Semântica (AgentDB + HNSW)
5. CLI Essentials
6. Hooks Básicos

### Trilha 2 — Uso Prático
1. SendMessage & Agent Teams
2. Templates de Colaboração
3. Dual-Mode (Claude + Codex)
4. Memory-Driven Development
5. Plugin Ecosystem
6. Background Workers em Ação
7. Segurança & Performance

### Trilha 3 — Avançado
1. RuVector Intelligence
2. Consenso Distribuído
3. Hooks Customizados & ReasoningBank
4. Plugin Development
5. Federation Zero-Trust
6. Guidance Control Plane
7. Multi-Provider Routing
8. Produção: Deploy, CI/CD & Observabilidade

## Sobre

- **Formato:** [ARCKHÉ AI](https://linnoff88-dev.github.io/arckhe-ruflo/)
- **Licença:** MIT
- **Tema:** Dark mode default + light mode toggle
- **Stack:** HTML + Tailwind CSS (CDN) + JavaScript vanilla — sem build step

## Créditos

- Projeto Ruflo: [github.com/ruvnet/claude-flow](https://github.com/ruvnet/claude-flow)
- Formato e curso: [ARCKHÉ AI](https://linnoff88-dev.github.io/arckhe-ruflo/)
