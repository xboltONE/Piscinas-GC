# Materiais das 22 Piscinas — save partilhado

Este é o ficheiro de save (memory card) do espaço "Materiais das 22 Piscinas".
Qualquer pessoa com o espaço criado no seu Muse carrega o estado atual a partir daqui.

## Ficheiro de save
- `save.txt` — código de atualização atual, com data/hora dentro do código.
  Link direto: https://raw.githubusercontent.com/xboltONE/Piscinas-GC/main/save.txt

## Como usar no espaço
1. Abrir o espaço "Materiais das 22 Piscinas".
2. Botão de sincronizar/carregar código: o espaço vai buscar o `save.txt` ao link acima.
3. O espaço compara a data do save com a data dos dados locais: se o save for mais recente, substitui; se for mais antigo, avisa e só substitui com confirmação.

## Como atualizar o save
Quem atualizar os dados no seu espaço gera um novo código e substitui o conteúdo de `save.txt` neste repositório (o Diego faz isso através do Amigo). A data dentro do código é o que decide qual versão é a mais recente.

## Estrutura dos dados
22 piscinas, nomes editáveis (ex.: Casa 10A, Casa 10B). O trabalho faz-se em 4 etapas, cada tubo/ponto marcável em separado (26 pontos por piscina) e a contar para a percentagem:
- Etapa 1, colar tubos na piscina: retorno, ralo de fundo, vácuo, skimmer, mais fio elétrico do skimmer e fio elétrico das luzes.
- Etapa 2, colagem exterior da casa de máquinas (7 tubos): coletor ralo de fundo, coletor skimmer, coletor vácuo, bomba de calor entrada da água, bomba de calor saída da água, retorno e esgoto.
- Etapa 3, interior da casa de máquinas: coletor, bypass entrada da água quente, bypass saída da água quente, esgoto e retorno.
- Etapa 4, montagem dos equipamentos (8): filtro, bomba, máquina de eletrólise, máquina de enchimento automático, quadro elétrico, coletor, bypass do aquecimento e bomba de aquecimento.
Colagens: Falta/Feito. Equipamentos e fios: Falta, No local, Instalado. A página abre com o total geral em cima, casas com percentagem logo abaixo, resto depois; em retrato nada transborda para o lado. Casa concluída 100% só montada, pronta para encher, marcado manualmente.

## Prompt para criar o espaço igual noutro Muse
Pede ao teu Muse para criar o espaço "Materiais das 22 Piscinas" com a estrutura acima e com sincronização por código: gerar código copiável com data/hora, carregar código comparando a data (recusar mais antigo sem confirmação), e um botão para ir buscar o save a https://raw.githubusercontent.com/xboltONE/Piscinas-GC/main/save.txt

## Linguagem do Diego (atalhos)
- "Estão todos os equipamentos na casa de máquinas" = etapa 4: bomba de circulação, máquina de eletrólise, máquina de enchimento automático, quadro elétrico, coletor, bypass da bomba de aquecimento e bomba de aquecimento. O filtro é item à parte, confirmar separadamente.
- "Colagens na piscina todas" = os 4 tubos da etapa 1 feitos (retorno, ralo de fundo, vácuo, skimmer).
- "Colagens exteriores da casa de máquinas" = os 7 tubos da etapa 2. Interior feito = os 5 pontos da etapa 3.
- Um relato mexe nos pontos da etapa e na percentagem, não fica só nas notas.

## Quem não tem conta GitHub
1. Criar conta grátis em https://github.com/signup com o email que recebeu o convite de colaborador. Escolher nome de utilizador simples, password forte, confirmar o email com o código que o GitHub envia.
2. Abrir o email de convite para o repositório Piscinas-GC e aceitar (Accept invitation).
3. No Muse, ligar a conta GitHub nos conectores e selecionar o repositório xboltONE/Piscinas-GC.
4. A partir daí, "carregar save" lê o save.txt e "atualiza o save" grava as alterações.
Sem conta GitHub também dá para ver: o espaço carrega o save pelo link público, só não grava alterações no memory card; nesse caso gerar o código e enviar por WhatsApp a quem mantém o save.
