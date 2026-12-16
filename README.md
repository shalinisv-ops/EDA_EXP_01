**#Experiment 1: EDA in IPL Dataset**
**Aim:**
To perform Exploratory Data Analysis (EDA) on the IPL matches dataset and derive insights about matches per season, winning teams, toss decisions, and top venues.

**Algorithm / Procedure:**

**1.Import Libraries**
  Import pandas for data handling.
  Import matplotlib and seaborn for visualization.
**2.Load Dataset**
  Use pd.read_csv() to load the IPL matches dataset.
  Check dataset shape using .shape.
  View first 5 rows using .head().
**3.Matches per Season (Univariate Analysis)**
  Group data by season and count matches.
  Plot a bar chart to visualize growth/decline in matches.
**4.Top Winning Teams (Univariate Analysis)**
  Use value_counts() on the winner column.
  Plot top 5 winning teams in a bar chart.
**5.Toss Decisions (Univariate Analysis)**
  Count toss decision preferences (bat vs field).
  Plot results using a bar chart.
**6.Top Venues (Univariate Analysis)**
  Count matches per venue.
  Display top 5 venues with a horizontal bar chart.
**7.Draw Insights**
  Observe patterns in toss decisions.
  Identify teams with consistent winning trends.
  
  **Program**
  ```

# 1. Import Libraries
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

# 2. Load Dataset
df = pd.read_csv("matches (1).csv")

print("Dataset Shape:", df.shape)
print("\nFirst 5 Rows:")
print(df.head())

# 3. Matches per Season
matches_per_season = df['season'].value_counts().sort_index()

print("\nMatches per Season:")
print(matches_per_season)

plt.figure(figsize=(10,5))
matches_per_season.plot(kind='bar')
plt.title("Number of Matches per Season")
plt.xlabel("Season")
plt.ylabel("Number of Matches")
plt.xticks(rotation=45)
plt.tight_layout()
plt.show()

# 4. Top Winning Teams
top_teams = df['winner'].value_counts().head(5)

print("\nTop 5 Winning Teams:")
print(top_teams)

plt.figure(figsize=(9,5))
sns.barplot(x=top_teams.index, y=top_teams.values)
plt.title("Top 5 Winning Teams")
plt.xlabel("Teams")
plt.ylabel("Number of Wins")
plt.xticks(rotation=45)
plt.tight_layout()
plt.show()

# 5. Toss Decisions
toss_decisions = df['toss_decision'].value_counts()

print("\nToss Decisions:")
print(toss_decisions)

plt.figure(figsize=(6,4))
toss_decisions.plot(kind='bar')
plt.title("Toss Decision Preferences")
plt.xlabel("Toss Decision")
plt.ylabel("Number of Matches")
plt.tight_layout()
plt.show()

# 6. Top Venues
top_venues = df['venue'].value_counts().head(5)

print("\nTop 5 Venues:")
print(top_venues)

plt.figure(figsize=(9,5))
sns.barplot(x=top_venues.values, y=top_venues.index)
plt.title("Top 5 Venues Hosting IPL Matches")
plt.xlabel("Number of Matches")
plt.ylabel("Venue")
plt.tight_layout()
plt.show()

# 7. Draw Insights
print("\nINSIGHTS")
print("Mumbai Indians have the highest number of wins.")
print("Most teams prefer to field after winning the toss.")
print("Eden Gardens hosted the maximum number of matches.")
```



  **Output**
 <img width="980" height="725" alt="Screenshot 2026-12-16 085348" src="https://github.com/user-attachments/assets/66b84e60-f4f0-431d-ab89-2a23474b2788" />
 <img width="1167" height="653" alt="Screenshot 2026-12-16 085404" src="https://github.com/user-attachments/assets/a1f577c0-c0cc-47d1-aae0-311cd1cd037b" />
 <img width="862" height="561" alt="Screenshot 2026-12-16 085418" src="https://github.com/user-attachments/assets/1015b8cc-ffba-4998-853e-d9f8cab87f81" />
 <img width="1301" height="611" alt="Screenshot 2026-12-16 085438" src="https://github.com/user-attachments/assets/ed6fb4f4-4a8b-455b-97db-e1cb780c9a93" />
 <img width="1227" height="778" alt="Screenshot 2026-12-16 085511" src="https://github.com/user-attachments/assets/1a7e5b96-5ad7-4dd7-9ab5-503ec343d94e" />
 <img width="1097" height="797" alt="Screenshot 2026-12-16 085533" src="https://github.com/user-attachments/assets/2c45369c-e8f7-4199-b1e5-88b56b57f8d2" />
 <img width="1192" height="722" alt="Screenshot 2026-12-16 085547" src="https://github.com/user-attachments/assets/f806537d-46a6-4cdd-8c3f-278f576fd16b" />








 ** Result**
  This experiment is executed successfully



Highlight the stadiums hosting maximum matches.
