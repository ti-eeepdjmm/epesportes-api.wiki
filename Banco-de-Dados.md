## **Banco Relacional (PostgreSQL - Supabase)**
### **Tabelas principais:**

1. **users** (Usuários)
   - `id` (PK)
   - `nome`
   - `email` (único)
   - `senha` (hash)
   - `foto_perfil`
   - `time_favorito_id` (FK → teams, opcional)
   - `is_athlete` (boolean) *(true = atleta, false = usuário comum)*
   - `data_nascimento` (DATE, opcional)
   - `data_criacao`

2. **teams** (Times)
   - `id` (PK)
   - `nome`
   - `logo`
   - `criado_em`

3. **players** (Jogadores)
   - `id` (PK)
   - `user_id` (FK → users, opcional) *(se vinculado a um usuário)*
   - `team_id` (FK → teams)
   - `posicao`
   - `numero_camisa`

4. **lineup** (Escalação do Time)
   - `id` (PK)
   - `team_id` (FK → teams)
   - `match_id` (FK → matches)
   - `player_id` (FK → players)
   - `titular` (boolean) *(true = titular, false = reserva)*

5. **games** (Jogos)
   - `id` (PK)
   - `nome`
   - `descricao`
   - `regras`
   - `criado_em`

6. **matches** (Partidas)
   - `id` (PK)
   - `game_id` (FK → games)
   - `team1_id` (FK → teams)
   - `team2_id` (FK → teams)
   - `score_team1`
   - `score_team2`
   - `status` (agendada, em andamento, finalizada)
   - `data_hora`

7. **match_stats** (Estatísticas das Partidas por Time)
   - `id` (PK)
   - `match_id` (FK → matches)
   - `team_id` (FK → teams)
   - `gols`
   - `jogadores_gols` (JSONB) *(lista de jogadores que marcaram e a quantidade de gols)*
   - `faltas`
   - `chutes`
   - `penaltis`
   - `posse_bola`

8. **rankings** (Ranking de Jogadores)
   - `id` (PK)
   - `player_id` (FK → players)
   - `gols`
   - `assistencias`
   - `cartoes_amarelos`
   - `cartoes_vermelhos`

9. **team_standings** (Tabela de Classificação)
   - `id` (PK)
   - `team_id` (FK → teams)
   - `pontos`
   - `vitorias`
   - `empates`
   - `derrotas`
   - `gols_marcados`
   - `gols_sofridos`
   - `saldo_gols`

10. **mentions** (Menções nos posts e comentários)
   - `id` (PK)
   - `post_id` (FK → timeline_posts, opcional)
   - `comment_id` (FK → timeline_posts.comentarios, opcional)
   - `mentioned_user_id` (FK → users)
   - `mentioned_player_id` (FK → players, opcional)
   - `data_mencao`

11. **engagement_stats** (Métricas de Engajamento)
   - `id` (PK)
   - `user_id` (FK → users)
   - `posts_criados`
   - `comentarios_feitos`
   - `likes_recebidos`
   - `visualizacoes_videos`
   - `data_atualizacao`

12. **user_preferences** (Preferências do Usuário)
   - `id` (PK)
   - `user_id` (FK → users)
   - `tema_escuro` (boolean)
   - `notificacoes_ativas` (boolean)

---

## **Banco NoSQL (MongoDB)**
### **Coleções principais:**

1. **timeline_posts** (Posts da Resenha)
   ```json
   {
     "id": "uuid",
     "user_id": "id do usuário",
     "conteudo": "Texto do post",
     "midia": ["URL da imagem ou vídeo"],
     "reacoes": {
       "gostei": ["id_user1", "id_user2"],
       "monstro": ["id_user3"],
       "joga_muito": ["id_user4"],
       "golaço": ["id_user5"],
       "tirou_onda": ["id_user6"]
     },
     "comentarios": [
       {
         "user_id": "id do usuário",
         "conteudo": "Comentário",
         "data_comentario": "timestamp"
       }
     ],
     "data_postagem": "timestamp"
   }
   ```

2. **polls** (Enquetes)
   ```json
   {
     "id": "uuid",
     "user_id": "id do usuário que criou",
     "pergunta": "Qual time vai ganhar?",
     "opcoes": [
       {"opcao": "Time A", "votos": 10},
       {"opcao": "Time B", "votos": 5}
     ],
     "encerramento": "timestamp"
   }
   ```

3. **notifications** (Notificações)
   ```json
   {
     "id": "uuid",
     "user_id": "id do usuário",
     "tipo": "like, comentário, novo jogo",
     "referencia": "id do post/jogo",
     "data": "timestamp",
     "lida": false
   }
   ```

4. **user_activity** (Atividade dos Usuários)
   ```json
   {
     "id": "uuid",
     "user_id": "id do usuário",
     "tipo_atividade": "postagem, comentário, reação",
     "referencia": "id do post/comentário",
     "data_atividade": "timestamp"
   }
   ```

---

O banco suporta:
- **Escalação de jogadores para partidas específicas**
- **Usuários definindo um time favorito**
- **Opção para usuários se cadastrarem como atletas**
- **Armazenamento da data de nascimento dos usuários**
- **Integração entre estatísticas e escalação de partidas**
- **Armazenamento de estatísticas gerais de cada time na partida de forma separada, melhorando organização e eficiência**
- **Ranking de jogadores com gols, assistências e cartões**
- **Tabela de classificação de times, armazenando pontuação e desempenho**
- **Métricas de engajamento da Resenha, incluindo menções, usuários mais ativos e reações personalizadas**

