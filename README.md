# CXLibDoc

Rotina para liberação automática de documentos (alçadas) utilizando o modelo MVC `MATA094` no Protheus.

## Visão Geral

`CXLibDoc` automatiza operações de alçada (liberar, estornar, rejeitar, bloquear, transferir para superior) sobre diversos tipos de documentos (Compras, NF de Entrada, Solicitações, Contratos, Agronegócio) com validações de travas, consistência e mensagens de retorno padronizadas.

- Usa o modelo MVC da rotina padrão (MATA094)
- Realiza locks controlados e tolerantes em tabelas envolvidas (`SCR` e a tabela do documento).
- Permite forçar o usuário liberador (via `U_CXSetUsr` ou `PswSeek`).
- Retorna sempre um array com status da operação e mensagens amigáveis.
- Pensada para execuções automáticas

## Parâmetros recebidos

```advpl
    cFilDoc   AS Character //01 Filial do documento (def cFilAnt)
    cNumDoc   AS Character //02 Número do documento (OBRIGATÓRIO)
    cTipoDoc  AS Character //03 Tipo do documento (def 'PC')
    cUserLib  AS Character //04 Usuário liberador (def __cUserID)
    cOperID   AS Character //05 Operação (def OP_LIB)
    cJustif   AS Character //06 Justificativa (def '')
    lForcaUsr AS Logical   //07 Força usar o usuário passado (def .T.)
```

## Tipos de Documento Suportados

- `PC`/`IP`/`AE`: Pedido de Compras / Item Pedido / Autorização de Entrega
- `NF`: Nota de Entrada
- `SC`: Solicitação de Compras
- `SA`: Solicitação ao Armazém
- `CP`: Contrato de Parceria
- `CO`: Cotação
- `ST`: Solicitação de Transferência
- `RV`/`IR`/`CT`/`IC`: Contratos (revisões)
- `MD`/`IM`: Medições
- `A1` ~ `A9`: Agronegócio (quando `OGXUtlOrig()` estiver disponível)

## Operações Suportadas

- `OP_LIB`: Liberação
- `OP_EST`: Estornar
- `OP_SUP`: Superior
- `OP_TRA`: Transferir p/ Superior
- `OP_REJ`: Rejeição
- `OP_BLQ`: Bloqueio

## Retorno

A função retorna um array `aRet` com 4 posições:

1. `lRET_OK`: lógico — operação realizada (.T./.F.)
2. `cRET_ID`: character — ID do erro (ou contexto)
3. `cRET_MSG`: character — mensagem detalhada
4. `cRET_SOL`: character — sugestão de solução

## Exemplo de Uso

```advpl
#Include 'CXLibDoc.ch'

User Function ExemploLibDoc()
    Local aRet := {}
	
	//-- Os parâmetros nomeados usando TLPP
    aRet := U_CXLibDoc(
						cFilDoc		= cFilAnt	// ou informe explicitamente
					,	cNumDoc		= '214368'	
					,	cTipoDoc 	= 'PC'		
					,	cUserLib 	= __cUserID	
					,	cOperID  	= OP_LIB	
					,	cJustif  	= 'Liberação automática conforme processo'
					,	lForcaUsr 	= .T.
    				)

    If aRet[lRET_OK]
        FwAlertInfo('Documento liberado com sucesso!')
    Else
        FwAlertError('Erro na liberação: ' + aRet[cRET_ID] + CRLF +
                     'Mensagem: ' + aRet[cRET_MSG] + CRLF +
                     'Solução: ' + aRet[cRET_SOL])
    EndIf
Return
```

## Boas Práticas

- Sempre informe `cJustif` quando for necessário manter histórico.
- Use `lForcaUsr := .T.` somente quando o fluxo exige operar como outro usuário.
- Verifique se o documento está fechado por outro usuário, a rotina já tenta lock com tolerância, mas retorna mensagem clara em caso de travas.

## Logs e Mensagens

- A rotina usa `_ConOut(...)` para registrar passos e mensagens no log (`LogMsg`).
- Em caso de erro, preenche variáveis compartilhadas `cCodErr`, `cMsgErr`, `cSoluc`, `cMsg`, `_lErro` para consumo por outras rotinas.

## Histórico

- 12/08/2019: Suporte para setar usuário.
- 30/09/2019: Tratamento de registro locado.
- 23/10/2019: Integração `CXSetUsr`.
- 30/09/2020: Revisão de mensagens de erro.
- 22/02/2022: Correção de log.
- 29/11/2022: Revisão leve.
- 06/12/2025: Revisão leve.

## Licença

Software fornecido "tal como está"; use por sua conta e risco.
