# Evidencias-laudo-ruido-vitoria-regia
 Registros audiovisuais das medições acústicas (Pontos 1 a 6) referentes ao Laudo de Ruído Ambiental da Vitoria Regia Farmacia de Manipulação Ltda (Processo REQ_0093/2026 - SEDEMAT/Araguaína-TO).

# METODOLOGIA DE REGISTRO E ANÁLISE DE DADOS
As medições de ruído foram registradas por meio de vídeos gravados com o smartphone Samsung Galaxy S24+, posicionado de forma a capturar simultaneamente o visor (display) do decibelímetro e o ambiente de medição. Os arquivos de vídeo foram armazenados neste repositório digital permanente.

A partir dessas gravações, foram extraídos quadros (frames) em intervalos de 30 segundos, utilizando o software FrameExtractor no sistema operacional Linux Mint 22.3 "Zena", com o objetivo de registrar os valores exibidos no equipamento em momentos representativos de cada ponto de medição.

Os 30 quadros extraídos foram organizados em pastas individuais. Dentro de cada diretório, executou-se no terminal o comando img2pdf frame_000{01..30}.jpg -o parte1.pdf para converter as 30 imagens em um único documento PDF.

Os dados obtidos foram inicialmente organizados e revisados com o auxílio de uma ferramenta de inteligência artificial (Google Gemini), visando à conferência preliminar de legibilidade e consistência dos valores. Em seguida, todas as informações foram verificadas individualmente, quadro a quadro, pela engenheira ambiental responsável, de modo a garantir a fidelidade dos dados utilizados no laudo.

Este repositório que contém os vídeos originais e os quadros extraídos, assegurando a rastreabilidade e a possibilidade de auditoria dos registros.

Como informações adicionais, destacam-se os aplicativos de código aberto (open source) utilizados no fluxo de trabalho: o Deskflow, empregado para operar simultaneamente os sistemas Linux (notebook) e Windows (computador de mesa), e o Flameshot, utilizado para capturar telas e facilitar a troca de informações entre os dois ambientes.