Foram implementadas as correções e o aprofundamento normativo solicitado para a análise de conformidade de registro de gestão:
1. Adequação Normativa da Natureza da Despesa (Dispensa Legal de Nota Fiscal)
Classificação Diferenciada para Auxílios e Bolsas (3.3.90.18): O motor de auditoria (tanto na IA quanto no motor normativo especialista) agora reconhece automaticamente processos de Auxílio Financeiro a Estudantes, bolsas acadêmicas e diárias.
Documento Hábil Reconhecido: Conforme os arts. 62 a 64 da Lei nº 4.320/1964 e a Macrofunção SIAFI 020314, o documento hábil de liquidação e comprovação é a Lista de Credores Bancária / PIX (CONLX) acompanhada da Nota de Lançamento de Sistema (NS), despacho autorizativo do Ordenador de Despesas e comprovantes de participação acadêmica.
Supressão de Restrições Indevidas: Não é mais exigida Nota Fiscal mercantil (DANFE), termo de ateste em nota, certidões fiscais de pessoa jurídica (SICAF/CND/CRF) ou retenções tributárias da IN RFB nº 1.234/2012 para beneficiários pessoas físicas de auxílios estudantis.
2. Análise Criteriosa da Escrita nas Descrições Contábeis (Macrofunção SIAFI 020314)
Foi inserido um módulo de exame textual no relatório de auditoria:
Transcrição Fiel: Extrai e exibe o texto exato registrado no campo OBSERVAÇÃO da Nota de Lançamento (NS) ou do documento SIAFI.
Verificação de Elementos Essenciais:
Objeto e finalidade do gasto público (ex.: Auxílio Financeiro Eventual de alimentação);
Unidade demandante de origem (IFS Campus Lagarto/SE);
Evento e destino (Mostra Nacional de Robótica - MNR 2026);
Localidade geográfica e intervalo temporal exato (João Pessoa/PB, entre 23 e 29/11/2026);
Vinculação formal ao Processo Administrativo SEI (Processo nº 23288.000650/2026-29);
Adequação da célula orçamentária (33901801) e empenho vinculado.
Apontamento de Gralhas e Rigor Linguístico: O sistema avalia a escrita contábil e aponta falhas materiais de digitação (como a grafia de "MA CIDADE" em vez de "NA CIDADE"), emitindo parecer formal sobre se a falha material compromete ou não a validade jurídica e a fidedignidade da liquidação.
3. Simulação e Exemplos na Interface
Adicionado um botão de teste rápido "Auxílio Estudantil (Sem NF)" tanto no painel de seleção quanto na tela de auditoria, permitindo conferir a análise completa deste caso com parecer conclusivo "SEM OCORRÊNCIA" e detalhamento contábil.