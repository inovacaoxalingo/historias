# Hora da História Xalingo

Central das histórias narradas da Xalingo Brinquedos.
Publicado em https://inovacaoxalingo.github.io/historias/

Para incluir uma história nova, edite a lista `HISTORIAS` no fim do `index.html`
(status: "ok", "breve" ou "oculto"). O menu (inovacaoxalingo.github.io/menu)
lê essa mesma lista na busca dele.

Cada história abre no player da própria página: as cenas trocam no segundo
indicado em `cenas[].t`, o texto de `cenas[].leg` aparece embaixo da imagem e
`audio` é o arquivo da narração. Sem `audio`, o player roda em prévia.

Arquivos de cada história ficam numa pasta própria, por coleção:
`aventuras-biblicas/jonas/` tem `arte.webp` (a cena do quebra-cabeça, usada na capa),
as imagens das cenas (`jonas-c1.webp`...) e `narracao.m4a` (narração com música).
Esses arquivos e os tempos das falas saem do renderizador de vídeo da história.

Experiências com página própria (como o gibi animado do Guardião Cromo, em
`herois/guardiao-cromo/`) entram na lista com o campo `url`: o cartão abre a
página direto e elas não entram no player nem na Hora de dormir.

O gibi animado do Quebra-cabeça Grandes Civilizações 360° (ref. 2129.8), com as 4 histórias
(Egito, Grécia, Roma e Inca), fica em `civilizacoes/grandes-civilizacoes/`, na coleção "Grandes Civilizações".
Original e programas de montagem: Y:\\DADOS_DEP\\100 - CLAUDE MEMORIAS XALINGO\\qc-onda-civilizacoes-950\\historinha.

Histórias com imagens quadradas (como as da Memória da Fé Big, ref. 2085.4) usam
`"razao": 1`, e `seloTxt` troca o texto da etiqueta da cena do produto.

Links úteis:
- História direto: `.../historias/?h=jonas-e-a-baleia`
- Histórias de um brinquedo (para o QR do adesivo): `.../historias/?ref=20810`
- Uma coleção: `.../historias/?c=biblicas`

Medição: Google Analytics (GA4, mesma propriedade do Menu, Manuais e RA), grupo
de conteúdo "Historias", sem anúncios e sem sinais do Google. Eventos
`select_content` com `content_type` = historia, historia_link, historia_fim,
hora_de_dormir e hora_de_dormir_fim.

© Xalingo Brinquedos. Todos os direitos reservados.
