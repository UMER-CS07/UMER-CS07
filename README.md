<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/UMER-CS07/UMER-CS07/main/assets/skyline.png">
  <img width="100%" src="./assets/skyline.gif" alt="Mehar Umer — full-stack developer, React Native, computer vision and applied ML. A neon train crosses the skyline at sunset.">
</picture>

<p align="center">
  <a href="https://umer-cs07.github.io/"><strong>Portfolio ↗</strong></a> &nbsp; · &nbsp;
  <a href="https://ecommerce-fullstack-design-woad.vercel.app/">Store demo ↗</a> &nbsp; · &nbsp;
  <a href="https://umer-cs07.github.io/cpu-scheduling-simulator/">CPU demo ↗</a>
</p>

I’m a BSCS student at the **University of Management and Technology**. I build web and mobile apps for problems I run into, from finding an eleventh player for a cricket match to settling a group bill.

### Selected projects

<p align="center">
<a href="https://github.com/UMER-CS07/11th-man"><picture>
  <source media="(max-width: 700px) and (prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/UMER-CS07/UMER-CS07/main/assets/eleven-small.png">
  <source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/UMER-CS07/UMER-CS07/main/assets/eleven-small.gif">
  <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/UMER-CS07/UMER-CS07/main/assets/eleven.png">
  <img width="49%" src="./assets/eleven.gif" alt="11th Man — cricket matchmaking and live scoring with React Native and Supabase">
</picture></a> <a href="https://github.com/UMER-CS07/ecommerce-fullstack-design"><picture>
  <source media="(max-width: 700px) and (prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/UMER-CS07/UMER-CS07/main/assets/market-small.png">
  <source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/UMER-CS07/UMER-CS07/main/assets/market-small.gif">
  <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/UMER-CS07/UMER-CS07/main/assets/market.png">
  <img width="49%" src="./assets/market.gif" alt="Marketplace — storefront and inventory dashboard with Rails, React and MySQL">
</picture></a>
<br>
<a href="https://github.com/UMER-CS07/splitwise-pro"><picture>
  <source media="(max-width: 700px) and (prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/UMER-CS07/UMER-CS07/main/assets/split-small.png">
  <source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/UMER-CS07/UMER-CS07/main/assets/split-small.gif">
  <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/UMER-CS07/UMER-CS07/main/assets/split.png">
  <img width="49%" src="./assets/split.gif" alt="Splitwise Pro — shared expenses and group balances with Python and JavaScript">
</picture></a> <a href="https://github.com/UMER-CS07/cpu-scheduling-simulator"><picture>
  <source media="(max-width: 700px) and (prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/UMER-CS07/UMER-CS07/main/assets/cpu-small.png">
  <source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/UMER-CS07/UMER-CS07/main/assets/cpu-small.gif">
  <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/UMER-CS07/UMER-CS07/main/assets/cpu.png">
  <img width="49%" src="./assets/cpu.gif" alt="CPU Scheduler — compare scheduling algorithms with Python and JavaScript">
</picture></a>
</p>

### Inside 11th Man

<picture>
  <source media="(max-width: 700px) and (prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/UMER-CS07/UMER-CS07/main/assets/match-replay-small.png">
  <source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/UMER-CS07/UMER-CS07/main/assets/match-replay-small.gif">
  <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/UMER-CS07/UMER-CS07/main/assets/match-replay.png">
  <img width="100%" src="./assets/match-replay.gif" alt="Sample over in 11th Man. One run, four, a wide, a dot ball, two runs, a wicket and a six take the score from 42/1 to 56/2.">
</picture>

**Seven deliveries, six legal balls.** Watch the wide (`Wd`) take the score from 47 to 48 while the over stays at 5.2. I track runs and legal deliveries separately, then use Supabase Realtime to refresh the scorecard as each ball comes in.

[Scoring logic](https://github.com/UMER-CS07/11th-man/blob/main/app/%28user%29/scorer.tsx) · [Scorecard updates](https://github.com/UMER-CS07/11th-man/blob/main/app/%28user%29/scorecard.tsx)

### Current research

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/UMER-CS07/UMER-CS07/main/assets/silent-sense.png">
  <img width="100%" src="./assets/silent-sense.gif" alt="SilentSense — Can Wi-Fi signals reveal motion? My final-year project on Wi-Fi channel state information (CSI).">
</picture>

For my final-year project, **SilentSense**, I’m studying how a person moving through a room changes the way Wi-Fi signals reach a receiver. I’m looking for patterns in channel state information (CSI) that reveal that movement.

### Code walkthroughs

<details>
<summary><strong>Marketplace</strong> · What happens when you add the same item twice?</summary>

The Rails API looks up the product in the signed-in shopper’s cart. If it finds a match, it increases the quantity on that row. React reads the updated cart through a shared context.

[Rails controller](https://github.com/UMER-CS07/ecommerce-fullstack-design/blob/main/backend/app/controllers/api/v1/cart_items_controller.rb) · [React cart context](https://github.com/UMER-CS07/ecommerce-fullstack-design/blob/main/frontend/src/context/CartContext.jsx)

</details>

<details>
<summary><strong>Splitwise Pro</strong> · How does a shared bill turn into individual balances?</summary>

Say I cover a 900-rupee lunch for three of us. The app records three equal shares of 300 rupees, then creates a pending payment for each of the two friends who owe me.

[Expense and settlement logic](https://github.com/UMER-CS07/splitwise-pro/blob/main/app.py)

</details>

<details>
<summary><strong>CPU Scheduler</strong> · How do five algorithms get a fair comparison?</summary>

Each algorithm gets its own copy of the same process list. That keeps changes from one run out of the next. The simulator compares average waiting times and identifies the lowest and highest for that workload.

[Simulation runner](https://github.com/UMER-CS07/cpu-scheduling-simulator/blob/main/services/simulator.py) · [Comparison logic](https://github.com/UMER-CS07/cpu-scheduling-simulator/blob/main/services/comparator.py)

</details>

### Toolbox

<p align="center">
  <img width="90%" src="https://skillicons.dev/icons?i=ruby,rails,react,ts,js,py,opencv,tensorflow,supabase,postgres,mysql,git&amp;theme=dark&amp;perline=12" alt="Ruby, Rails, React, TypeScript, JavaScript, Python, OpenCV, TensorFlow, Supabase, PostgreSQL, MySQL and Git">
</p>

### GitHub activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/UMER-CS07/UMER-CS07/output/github-contribution-grid-snake-dark.svg">
  <img width="100%" alt="Animated snake moving across my GitHub contribution grid" src="https://raw.githubusercontent.com/UMER-CS07/UMER-CS07/output/github-contribution-grid-snake.svg">
</picture>

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=UMER-CS07&amp;hide_border=true&amp;background=10132D&amp;ring=71F4E8&amp;fire=FF81C5&amp;currStreakLabel=71F4E8&amp;sideLabels=CFD2EC&amp;currStreakNum=FFFFFF&amp;sideNums=FFFFFF&amp;dates=BCABFF" alt="GitHub contribution streak for UMER-CS07">
</p>

<p align="center">
<a href="https://umer-cs07.github.io/"><picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/UMER-CS07/UMER-CS07/main/assets/nightfall.png">
  <img width="100%" src="./assets/nightfall.gif" alt="Explore Mehar Umer’s portfolio at umer-cs07.github.io">
</picture></a>
</p>
