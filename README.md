# RF Next Companion 2.0.0-beta.85

Corrige a captura Pktmon que permanecia ocupada após o encerramento do controlador ou do Companion. O próximo início recupera automaticamente apenas uma sessão comprovadamente pertencente à mesma instalação, com o processo anterior encerrado.

A captura em tempo real usa destino NUL para não produzir ETL no encerramento. A limpeza manual exige confirmação e preserva sessões externas ou de origem desconhecida.

Instale pelo atualizador do Companion ou pelo instalador desta versão. Feche o Companion pela opção Sair antes da instalação; o jogo pode continuar aberto.

Manifesto e procedência assinados com Ed25519; SHA256SUMS.txt confere o instalador. Executável sem Authenticode por decisão do projeto. Compatibilidade Windows 10 incluída, sem ensaio em máquina física Windows 10 nesta entrega.
