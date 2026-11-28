# Recomendação de Regiões para Novos Empreendimentos

Projeto desenvolvido como Trabalho de Conclusão do MBA em Ciência de Dados da Universidade de Fortaleza (UNIFOR).

O objetivo é desenvolver um sistema capaz de recomendar regiões urbanas com maior compatibilidade comercial para diferentes tipos de empreendimentos, a partir da análise dos perfis de estabelecimentos existentes.

O estudo utiliza dados georreferenciados de 14.323 estabelecimentos comerciais de Fortaleza (CE), distribuídos em 324 zonas e 64 categorias de atividades.

**Principais técnicas utilizadas:**
- Python e Pandas para preparação e análise dos dados;
- TF-IDF para representação dos perfis comerciais;
- Similaridade por cosseno para comparação entre regiões;
- Ranking híbrido combinando volume e similaridade comercial;
- Validação espacial para avaliação dos métodos;
- Visualizações e análise da interpretabilidade das recomendações.

O sistema busca identificar regiões com características comerciais semelhantes às de áreas de referência, sem estimar probabilidades de sucesso financeiro ou viabilidade econômica dos empreendimentos.
