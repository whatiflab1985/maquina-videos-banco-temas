# Banco de temas — Máquina de Vídeos e Shorts

Repositório: https://github.com/whatiflab1985/maquina-videos-banco-temas
URL que a máquina local busca ao abrir (com internet):
https://raw.githubusercontent.com/whatiflab1985/maquina-videos-banco-temas/main/temas.json
Comportamento na máquina: buscar ao abrir, guardar cache local,
mostrar versão/data do banco, offline usar cache ou banco embutido,
nunca travar a tela esperando a rede.

Repositório público SOMENTE com o banco de temas/ideias (`temas.json`).
Nenhum dado pessoal, nenhum projeto do usuário — projetos ficam no
navegador local dele.

## Como funciona
- A máquina local (HTML no desktop do Leonardo) busca `temas.json`
  neste repositório ao abrir, quando há internet, e guarda cache.
- Offline, usa o cache ou o banco embutido no arquivo.
- Muse atualiza `temas.json` em rotina semanal com vidIQ
  (outliers, trending, keyword research, outliers TikTok),
  pontuando Alcance / Inscritos / Monetização (0–100) e Potencial.

## Formato de temas.json
{
  "versao": "2026.12.12",
  "atualizado_em": "2026-12-12",
  "fonte": "vidIQ + curadoria",
  "tipos": {
    "<slug-do-tipo>": {
      "temas":  [ { "titulo": "...", "potencial": 0, "alcance": 0,
                    "inscritos": 0, "monetizacao": 0, "porque": "..." } ],
      "ideias": [ { "titulo": "...", "potencial": 0, "alcance": 0,
                    "inscritos": 0, "monetizacao": 0, "porque": "..." } ]
    }
  }
}

Regras: exatamente 10 temas + 10 ideias por tipo (16 tipos desde
2026-12-12, versão 2026.12.12-2), sem duplicados, notas 0–100,
temas evergreen fortes + sazonais da época.

Tipos adicionados em 2026-12-12 (demanda validada no vidIQ, BR):
- `saude-fitness-longevidade` — Saúde/Fitness/Longevidade (pedido do
  usuário). Regra: educacional; sem diagnóstico, sem promessa de
  cura/emagrecimento, sem recomendação médica personalizada.
- `culinaria-receitas-praticas` — Culinária/Receitas práticas.
  Regra: receita testada; segurança alimentar; sem promessa de saúde.
- `produtividade-habitos-foco` — Produtividade/Hábitos/Foco.
  Regra: método honesto; sem promessa de resultado garantido.
- `casa-organizacao-limpeza` — Casa/Organização/Limpeza.
  Regra: segurança com produtos químicos (nunca misturar, ventilar).
Manter os mesmos slugs nas atualizações para o mapa tipo→categoria
da máquina seguir válido.
