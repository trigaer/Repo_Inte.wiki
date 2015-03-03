Nome do Projeto: **ONU 110 +**
**Marketing**
	O equipamento ONU 1P, é um equipamento que poderá ser instalado tanto na residência como no “poste”.
	Pelo fato do equipamento pode ser utilizado no “poste”, este deverá atender a tensão de 24 Volts, por ser padrão para equipamentos instalados no “poste”.
	Target do produto é de $26.
	Pelo tamanho do equipamento, tomando como base o modelo de referência da Marvell, o equipamento deverá ser pequeno.

**Hardware**

* Tensão de alimentação: 24 Volts / 0.5 A 
        _Como será utilizado em poste, o padrão utilizado é de 24 Volts. Está previsto utilizar a fonte de alimentação do WOM._

* Módulo ótico SFF SC/PC / classe B+ ou C+ / 2 x 10 / G984.5 / GPON/EPON
	_O módulo não pode ser do tipo pigtail devido ao tamanho do equipamento, com isso nosso GGF melhora._

* Conector Giga Ethernet + magnetic (JDGD10680001 20150211 REV.A 巴西ITB)
	_O conector deverá ser com “clique” invertido, isto devido a aba do equipamento._
 
* Conector Jack
	_Será utilizado o mesmo utilizado no produto WOM. Isto por ser item corrente._

* PCB (Er <3.8 / temp > 200°C / 4 layers)
	_Devido as características do projeto como barramentos de alta velocidade, BGAs, etc... a placa não pode empenar e precisamos garantir a integridade de sinais.
	A produção da placa será montada com a WorldMastery, lead time de 3 meses para fabricar e enviar a placa._

* LED (PWR, uma cor/ LOS, uma cor / PON, duas cores / LINK & ACT)
	-_LED PON deverá ter duas cores para diferenciar se o firmware atual está atendendo GPON ou EPON. 
	-LED ALARM deverá ser do tipo vermelho. 
	-LED PWR deverá ser da cor verde.
	-Todos os LEDs deverão ser do tipo 180°, para facilitar a construção do guia de luz.
	-Basicamente serão dois tipos de cores: verde e vermelho (Código Intelbras: VD  1730155/ VM 1730142)_

* SoC [Marvell (88F6601)]
	_A solução tem o melhor custo benefício quando comparado ao concorrente Lantiq e BroadCom (Marvell $3.6, BroadCom $6.3 e Lantiq $10)._

**Software**

* Página WEB
	_Ficou acordado que a primeira versão do produto ONU 1P não deverá comtemplar página WEB, mas que num segundo momento este deverá ser atualizado. A página WEB deverá comtemplar as seguintes funções:
	-PPPoE;
	-Autenticação (Login e Senha);
	-Reset;
	-Funcionamento atual GPON ou EPON;
	-Gráfico Rx e Tx;
	-ALARM (quais os possíveis problemas do equipamento);
	-Status._

* Função dos LEDs
        _No lugar de LOS considere ALARM._

* Atualização de firmware
	_O cliente poderá atualizar o equipamento ao baixar os arquivos de atualização.
	Manter sempre dois firmwares, um para GPON e outro para EPON._

**Design Industrial**

        _Sem tampografia, nameplate em baixo relevo e alto relevo._

**Mecânica**

* Forma de fechamento do equipamento
	_O equipamento será fechado por pressão, e não por parafusos. O equipamento não será aberto, com isso também se diminui o GGF._

* Posição da Placa dentro do equipamento
	_O equipamento será montado com os conectores do lado de cima da placa._

* Temperatura de funcionamento 
	_A temperatura normal de funcionamento é de 48°C, este dado foi medido com pirômetro e com equipamento aberto._

* Posição dos LEDs
	_Justificativa: Os leds deverão estar próximos a borda da placa para facilitar o desenvolvimento do guia de luz. Os LEDs deverão estar posicionados do lado do conector do módulo ótico._

* Suporte parede
	_Pendente com o Diego._

* Pés emborrachados
	_Pendente com o Diego_

* Molde
	_Deverá ter gavetas devido ao alto relevo das informações, aumentando assim o custo do molde._

**Embalagem **
        _Em aberto_
**Manuais**
        _Em aberto_
**IND**
        _Em aberto_
**Jiga de testes**
        _Em aberto_