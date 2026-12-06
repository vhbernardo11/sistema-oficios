# LEXVANCE Protocol V0.2 — registro técnico
Data: 06/12/2026. Avelar & Monteluz Advocacia é fictício.
## Entrega local
Pacote ZIP distribuído no chat; V0.1 preservada. Python, HTTP local em 127.0.0.1 e PDFium (pypdfium2 5.8.0). PDF.js não foi instalado por falha de DNS/acesso ao registro npm no ambiente de desenvolvimento. O código funcional fica fora deste repositório público; esta pasta registra somente a documentação demonstrativa.
## Implementado
Seleção de PDF, limite técnico 50 MB, perfil eproc 11 MB decimais (critério conservador), limite manual e-SAJ, contagem real de páginas, renderização PNG, navegação/zoom, extração de texto por página, busca textual na página, checklist e exportação TXT. Dois PDFs sintéticos com 3 e 2 páginas. Sem OCR, compressão, divisão, protocolo ou validação de assinatura.
Fonte: https://www.tjsp.jus.br/eproc/Duvidas/Duvida?id=46 (consulta 06/12/2026).
## Evidências
API local testada por cliente HTTP: contagens 3 e 2; renderização e texto da página 2; PDF corrompido e arquivo vazio rejeitados; página fora de intervalo e acesso sem token rejeitados.
Interface testada separadamente em Chromium com respostas gravadas do motor e amostras sintéticas: seleção, navegação, busca, zoom, limites, exportação, erro, limpeza e largura móvel; ausência de erros JS nesse ensaio.
Bloqueio: navegador de testes não conseguiu navegar até o servidor local (ERR_BLOCKED_BY_ADMINISTRATOR); integração completa navegador-servidor e execução no Windows do usuário pendentes. Não usar dados reais até revisão de segurança. Nenhum recurso pago nem publicação.
## Próxima versão
V0.3 — união e divisão local de PDFs, preservando originais; validar ordem, número de páginas, limites, integridade e alertar sobre invalidação de assinatura.
