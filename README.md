*---------------------------------------------------------------------*
* Programa : ZMM_RP_KRD_QUEUE_PROCESS
* Objetivo : Processar a fila Kardex após MIGO 101
*
* Fluxo:
*   1. Lê registos pendentes da tabela ZMM_KRD_QUEUE
*   2. Monta a tabela esperada pela classe ZCL_MM_STORAGE_PROC
*   3. Chama o método EXEC_PLAN_NEC_AFTER_RECEPTION
*   4. Atualiza a fila com sucesso ou erro
*   5. Gera spool final para análise do job
*
* Observação:
*   - Este programa deve ser executado em background via SM36.
*   - A BAdI MB_DOCUMENT_BADI apenas grava a fila.
*   - O processamento pesado fica neste report/job.
*---------------------------------------------------------------------*
