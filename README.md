# Unificador de CSV

## Descrição
Esta é uma aplicação web que permite unificar múltiplos arquivos CSV em um único arquivo, removendo automaticamente registros duplicados.

## Funcionalidades
- ✅ Upload de múltiplos arquivos CSV
- ✅ Unificação automática de dados
- ✅ Remoção de registros duplicados
- ✅ Interface responsiva e intuitiva
- ✅ Download do arquivo unificado
- ✅ Estatísticas do processamento

## Como usar

1. **Abrir a aplicação**: Abra o arquivo `unificador_csv.html` em qualquer navegador web moderno.

2. **Selecionar arquivos**: 
   - Clique na área de upload ou arraste os arquivos CSV diretamente para a área pontilhada
   - Você pode selecionar múltiplos arquivos CSV de uma vez

3. **Processar**: 
   - Clique no botão "Processar Arquivos"
   - Aguarde o processamento (uma barra de progresso será exibida)

4. **Visualizar resultados**: 
   - Veja as estatísticas do processamento (arquivos processados, registros originais, duplicatas removidas, registros finais)

5. **Baixar resultado**: 
   - Clique em "Baixar CSV Unificado" para fazer o download do arquivo final

## Características técnicas

### Tratamento de CSV
- Suporte a campos com vírgulas (entre aspas)
- Codificação UTF-8
- Cabeçalhos automáticos
- Normalização de colunas diferentes entre arquivos

### Remoção de duplicatas
- Comparação completa de registros
- Mantém apenas a primeira ocorrência de cada registro único

### Interface
- Design responsivo (funciona em desktop e mobile)
- Drag & drop para upload de arquivos
- Feedback visual durante o processamento
- Animações suaves e modernas

## Compatibilidade
- Funciona em todos os navegadores modernos
- Não requer instalação de software adicional
- Processamento local (dados não são enviados para servidores externos)

## Limitações
- Arquivos muito grandes podem consumir muita memória
- Funciona apenas com arquivos CSV válidos
- Requer JavaScript habilitado no navegador

