## **Relational Database (PostgreSQL - Supabase)**
### **Main Tables:**

1. **users** (Users)
   - `id` (PK)
   - `name`
   - `email` (unique)
   - `password` (hash)
   - `profile_picture`
   - `favorite_team_id` (FK → teams, optional)
   - `is_athlete` (boolean) *(true = athlete, false = regular user)*
   - `birth_date` (DATE, optional)
   - `created_at`

2. **teams** (Teams)
   - `id` (PK)
   - `name`
   - `logo`
   - `created_at`

3. **players** (Players)
   - `id` (PK)
   - `user_id` (FK → users, optional) *(if linked to a user)*
   - `team_id` (FK → teams)
   - `position`
   - `jersey_number`

4. **lineup** (Team Lineup)
   - `id` (PK)
   - `team_id` (FK → teams)
   - `match_id` (FK → matches)
   - `player_id` (FK → players)
   - `starter` (boolean) *(true = starter, false = substitute)*

5. **games** (Games)
   - `id` (PK)
   - `name`
   - `description`
   - `rules`
   - `created_at`

6. **matches** (Matches)
   - `id` (PK)
   - `game_id` (FK → games)
   - `team1_id` (FK → teams)
   - `team2_id` (FK → teams)
   - `score_team1`
   - `score_team2`
   - `status` (scheduled, ongoing, finished)
   - `match_date`

7. **match_stats** (Match Statistics per Team)
   - `id` (PK)
   - `match_id` (FK → matches)
   - `team_id` (FK → teams)
   - `goals`
   - `players_goals` (JSONB) *(list of players who scored and goal count)*
   - `fouls`
   - `shots`
   - `penalties`
   - `ball_possession`

8. **rankings** (Player Rankings)
   - `id` (PK)
   - `player_id` (FK → players)
   - `goals`
   - `assists`
   - `yellow_cards`
   - `red_cards`

9. **team_standings** (Team Standings)
   - `id` (PK)
   - `team_id` (FK → teams)
   - `points`
   - `wins`
   - `draws`
   - `losses`
   - `goals_scored`
   - `goals_conceded`
   - `goal_difference`

10. **mentions** (Mentions in Posts and Comments)
   - `id` (PK)
   - `post_id` (FK → timeline_posts, optional)
   - `comment_id` (FK → timeline_posts.comments, optional)
   - `mentioned_user_id` (FK → users)
   - `mentioned_player_id` (FK → players, optional)
   - `mention_date`

11. **engagement_stats** (Engagement Metrics)
   - `id` (PK)
   - `user_id` (FK → users)
   - `posts_created`
   - `comments_made`
   - `likes_received`
   - `videos_watched`
   - `updated_at`

12. **user_preferences** (User Preferences)
   - `id` (PK)
   - `user_id` (FK → users)
   - `dark_mode` (boolean)
   - `notifications_enabled` (boolean)

---

## **NoSQL Database (MongoDB)**
### **Main Collections:**

1. **timeline_posts** (Resenha Posts)
   ```json
   {
     "id": "uuid",
     "user_id": "user id",
     "content": "Post text",
     "media": ["URL of image or video"],
     "reactions": {
       "like": ["id_user1", "id_user2"],
       "monster": ["id_user3"],
       "plays_great": ["id_user4"],
       "amazing_goal": ["id_user5"],
       "styled_on": ["id_user6"]
     },
     "comments": [
       {
         "user_id": "user id",
         "content": "Comment text",
         "comment_date": "timestamp"
       }
     ],
     "post_date": "timestamp"
   }
   ```

2. **polls** (Polls)
   ```json
   {
     "id": "uuid",
     "user_id": "user id of creator",
     "question": "Which team will win?",
     "options": [
       {"option": "Team A", "votes": 10},
       {"option": "Team B", "votes": 5}
     ],
     "expiration": "timestamp"
   }
   ```

3. **notifications** (Notifications)
   ```json
   {
     "id": "uuid",
     "user_id": "user id",
     "type": "like, comment, new game",
     "reference": "id of post/game",
     "date": "timestamp",
     "read": false
   }
   ```

4. **user_activity** (User Activity)
   ```json
   {
     "id": "uuid",
     "user_id": "user id",
     "activity_type": "post, comment, reaction",
     "reference": "id of post/comment",
     "activity_date": "timestamp"
   }
   ```

---

The database supports:
- **Player lineup tracking for matches**
- **Users selecting a favorite team**
- **Option for users to register as athletes**
- **Storage of users' birthdates**
- **Integration between match statistics and team lineups**
- **Storage of general statistics per team in each match for better organization**
- **Player rankings with goals, assists, and cards**
- **Team standings storing team performance metrics**
- **Resenha engagement metrics, including mentions, top users, and customized reactions**

