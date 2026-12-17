# Piscinas GC — save partilhado (memory card)

Este repositório é o memory card do espaço "Piscinas GC" (Materiais das 22 Piscinas).
Cada pessoa da equipa tem o espaço criado no seu Muse e carrega o estado atual a partir daqui.
As modificações de interface também ficam registadas aqui, com um print atual, para todos atualizarem o seu espaço igual.

![Print atual do espaço](print.svg)

## Ficheiros
- `save.txt` — código de atualização atual, com data/hora dentro do código.
  Link direto: https://raw.githubusercontent.com/xboltONE/Piscinas-GC/main/save.txt
- `print.svg` — print atual da página inicial do espaço. É substituído sempre que a interface muda.

## Como usar no espaço
1. Abrir o espaço "Piscinas GC".
2. Botão "Carregar save do GitHub": o espaço vai buscar o `save.txt` ao link acima.
3. O espaço compara a data do save com a data dos dados locais: se o save for mais recente, substitui; se for mais antigo ou igual, avisa e só substitui com confirmação.

## Como atualizar o save
Quem atualizar os dados gera um novo código e substitui o conteúdo de `save.txt` neste repositório (o Diego faz isso através do Amigo, dizendo "atualiza o save"). A data dentro do código decide qual versão é a mais recente. Antes de gravar, confirmar que o save publicado não é mais recente que o local.

## Interface atual (atualizar o teu espaço para ficar igual)
- Página inicial: percentagem geral no topo; logo abaixo, botões pequenos de acesso rápido com o número de cada casa (1A a 11B), tocar num botão abre logo essa piscina. No telemóvel são 8 botões por linha (3 linhas, última centrada); em ecrãs maiores 11 por linha (2 linhas). Os botões têm cor pelo avanço, graduando ponto a ponto, com legenda pequena por baixo: vermelho perto dos 0%, laranja a caminho, amarelo com as etapas 1+2 feitas (~42%), verde fraquinho depois da etapa 3 (~65%), verde cada vez mais forte e profundo ponto a ponto até ao verde forte dos 100% montada.
- Lista de piscinas em ordem numérica certinha: 1A, 1B, 2A, 2B, …, 9A, 9B, 10A, 10B, 11A, 11B. Os nomes são identidades, nunca posições: ordenar só a apresentação, nunca renomear casas por posição.
- Área "Notas" ao lado de "Piscinas": mostra todas as notas de todas as casas, linha a linha, agrupadas por piscina, com filtro por piscina e procura por texto (ex.: "sobrando", "coletor"). Tocar no nome de uma casa nas notas abre essa piscina.
- Em retrato no telemóvel nada transborda para o lado; notas longas truncadas nos cartões.

## Estrutura dos dados
22 piscinas (Casa 1A a Casa 11B). O trabalho faz-se em 4 etapas, cada ponto marcável em separado (29 pontos por piscina) e a contar para a percentagem:
- Etapa 1, colar tubos na piscina: retorno, ralo de fundo, vácuo, skimmer, fio elétrico do skimmer, fio elétrico das luzes e eletroduto da bomba de calor.
- Etapa 2, colagem exterior da casa de máquinas (7 tubos): coletor ralo de fundo, coletor skimmer, coletor vácuo, bomba de calor entrada da água, bomba de calor saída da água, retorno e esgoto.
- Etapa 3, interior da casa de máquinas (7 pontos, na ordem dos furos): skimmer, ralo de fundo, vácuo, entrada de água quente, saída de água quente, retorno e esgoto.
- Etapa 4, montagem dos equipamentos (8): filtro, bomba de circulação, máquina de eletrólise, máquina de enchimento automático, quadro elétrico, coletor, bypass da bomba de calor e bomba de aquecimento.
Colagens: Falta/Feito. Equipamentos e fios: Falta, No local, Instalado. Casa concluída 100% só montada, pronta para encher, marcado manualmente, nunca automático.
Percentagem com pesos pelo trabalho: colagem feita e equipamento instalado valem peso cheio (3), equipamento só "no local" vale um quarto disso (entregar não é instalar), fios valem menos (2) e a montagem final vale o dobro (6). Etapas 1+2 feitas ≈ 42–43%, etapas 1+2+3 ≈ 66%, tudo feito por montar ≈ 93%, só a montagem chega aos 100%. A mesma conta vale para cada casa, cartões, detalhe e total geral.
Formato do código: `PISCINAS22.1.<checksum>.<base64 JSON sem padding>`, JSON `{v, at, m:[[nome,"etapa+tipo"]], p:[[nome, notas, estados, montada 0/1]]}`, estados f=falta, l=no local, i=instalado/feito; checksum FNV-1a 32-bit sobre a string base64. Saves antigos (modelos anteriores) continuam a carregar, convertidos.

## Prompt para criar/atualizar o espaço igual noutro Muse
Pede ao teu Muse para criar ou atualizar o espaço "Piscinas GC" com a estrutura e a interface descritas acima (ver o print), com sincronização por código: gerar código copiável com data/hora, carregar código comparando a data (recusar mais antigo sem confirmação), e um botão para ir buscar o save a https://raw.githubusercontent.com/xboltONE/Piscinas-GC/main/save.txt. No fim, carregar o save.

## Linguagem da equipa (atalhos)
- "Estão todos os equipamentos na casa de máquinas" = etapa 4: bomba de circulação, máquina de eletrólise, máquina de enchimento automático, quadro elétrico, coletor, bypass da bomba de calor e bomba de aquecimento. O filtro é item à parte, confirmar separadamente.
- "Colagens na piscina todas" = os 4 tubos da etapa 1 feitos (retorno, ralo de fundo, vácuo, skimmer).
- "Colagens exteriores da casa de máquinas" = os 7 tubos da etapa 2. Interior feito = os 7 pontos da etapa 3.
- Distinguir sempre "no local" de "instalado"; furo feito não é tubo colado.
- Um relato mexe nos pontos da etapa e na percentagem, não fica só nas notas.

## Quem não tem conta GitHub
1. Criar conta grátis em https://github.com/signup com o email que recebeu o convite de colaborador. Escolher nome de utilizador simples, password forte, confirmar o email com o código que o GitHub envia.
2. Abrir o email de convite para o repositório Piscinas-GC e aceitar (Accept invitation).
3. No Muse, ligar a conta GitHub nos conectores e selecionar o repositório xboltONE/Piscinas-GC.
4. A partir daí, "carregar save" lê o save.txt e "atualiza o save" grava as alterações.
Sem conta GitHub também dá para ver: o espaço carrega o save pelo link público, só não grava alterações no memory card; nesse caso gerar o código e enviar por WhatsApp a quem mantém o save.
