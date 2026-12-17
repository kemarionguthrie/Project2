# Project2

<!--
  Product 2 Spec Template
  Copy everything in this file into the README.md of your Product 2 repository.
  Walkthrough, examples, and AI prompts: https://github.com/464squad/IEL/tree/main/projects/product-2
  Delete these instructions and the italic hints as you fill each section in.
  Privacy: no customer names, contact info, prices/revenue, or anything your partner asked to keep private.
-->

# [Organize Me]

> One line: Keep Up With Your Stocks And Spending.

**Partner:** [Co-Worker's Cleaning Service] · **Partner's role:** [Owner]
**Team:** [Kemarion Guthrie] · **Course:** CMP 343 Product 2 · **Last updated:** [12/16/2026]
**Live demo:** [file:///C:/Users/kemar/OneDrive/Desktop/CMP%20Code/CMP464BusinessProject2/StockOrganization.html]

---

## 1. About the Partner

*What do they do, who are their customers, and what are they trying to grow or improve?*

[My partner is my Co-worker I work with at TJ Maxx. She owns her own cleaning service in which she goes to people's houses and cleans them. She wants to make her job easier when it comes to keeping track of her stock and how much money she would be spending on products.]

---

## 2. Discovery Log

*One entry per conversation. Use the notes template from the Discovery Guide.*
 
### Conversation #1 · [12/6th] · [in person] · with [My Partner]
- **Their goals:** Having an easier way to budget and keep track of her cleaning products.
- **How the work happens today:** Her work focuses a lot on traveling and cleaning. 
- **Pain points** (how often · what it costs): She does most of the stocking herself, which can make it hard to keep track of everything she may have or not.
- **Tools they use now:** She keeps track of her receipts
- **What they've tried / wish existed:** Tried to keep track of storage and have other employees help
- **Best quote:** "If you can make this easier, I would be so appreciative"

### Conversation #2 · [12/12/2026] · …

--- I talked with my partner about how the code was going. She was interested in how the code works and how the program would display. I explained and showed her the rough edges of the code and how this will keep track of her cleaning products much more easily. 

## 3. Workflow Map (today)

*Show how the work happens now, step by step. Mark 🔴 slow · 🔁 repetitive · ❌ error-prone · 🕳️ falls through the cracks. Use a Mermaid diagram or a photo.*

mermaid

<img width="1098" height="2912" alt="image" src="https://github.com/user-attachments/assets/22eb4b4f-7ba1-466e-9034-215b328045d2" />
---

## 4. Problem Statement

> **When** going to the BJ's store,
> **My co-worker struggles to** keep track of the cleaning products she needs for her own cleaning service,
> **which costs her ** a lot of her own personal time, personal money, and stress when juggling this job and retail.
> **This happens because** she tends to spend more or less on products to keep up her stock.
> **Right now they** tried to keep up receipts and have her employees help, **but** it tends to fall back onto her the majority of the time.

**They'll know this is solved when:** My partner can see how much they have been truly spending and can adjust the number of items she should need and be able to use without any loss.

*Check: written about your partner, not you. Facts come from your discovery notes. No solution words (app, website, platform, dashboard, AI, automate…).*

---

## 5. Existing vs Desired Solutions

| Area | Today (existing) | Desired | Gap |
|---|---|---|---|
|Data storage & sync |Browser localStorage (stockRoomItems) on one device |Shared cloud database (e.g., Supabase) syncing across devices and staff |No multi-device persistence, backup, or shared state across browsers |
|Audit trail & accountability |Direct -/+ or inline edits with no history log |Record of quantity changes (who, when, used vs. restocked) |No movement history or accountability for stock changes |

**Solution type:** [a mix]. I made code where lists were helpful to keep track of tasks. By using that prior idea, creating a website for my partner would work since our issues are similar. 

---

## 6. Features & Benefits

| Feature (what it does) | Benefit for the partner | MVP or Later? |
|---|---|---|
|List |Keeping Track Of Her Items|MVP |
|Storage|Saves The List Of Items And Can Be Adjusted |MVP |
| | | |

**MVP (2–3 features):**
- Lists: The list feature is crucial due to the number of items my partner would need to keep track of
- Storage: The product must have some sort of storage to retain the information she needs and be easily accessed

**Later:**
- N/A

**Not doing:**
- Gas Adjustments: Focusing more on the Cleaning products before adding additional funds

---

## 7. Tech Stack & Architecture

### Surface
- **Surface:** [Web]
- **Why:** My partner will be able to utilize this website with ease. It's meant to be simple yet efficient for her to access without trouble. 

### Stack
| Piece | Choice | Why |
|---|---|---|
| Front end / interface |HTML, CSS, and vanilla JavaScript |Renders the StockRoom UI, inputs, -/+ quantity controls, inline editing, and live stock/value summary in a single page. |
| Back end / automation logic | | |
| Data |localStorage (stockRoomItems) |JSON array of{ name, qty, price } inventory items locally across page reloads without a database.|
| Outside services / APIs | | |
| Hosting / where it runs |Static web host or local browser |Runs as a static file in the user's browser and links locally to BusinessFrontPage.html. |

### Architecture
*Show how a trigger or request flows through the system.*

mermaid

<img width="1352" height="368" alt="image" src="https://github.com/user-attachments/assets/af36421c-3741-44f0-b68a-d7965b9bd56c" />


---

## 8. Solution Brief (for your partner)

*One page, written in **plain language**: no tech jargon. You should be able to hand this to your partner.*

**The problem we heard:** The problem is money and storage management.

**What we're building:** I'm building a small program to keep track of the products she's buying. This will provide the name, quantity, and price to give a rough estimate of how much she'll be spending in total. 

**How it will help:** This will help with keeping track of the specific products and brands she typically buys, budgeting her spending on how much she would need or not need, and avoiding constant trips to the store with an issue. 

**What you'll need to do:** I'll need to know how to create an interactive list of products. Doing so will give me greater access to achieving the goal of "stocking" up on the resources she needs and keeping count of the pricing and quantity. 

**What it won't do (yet):** What it won't (potentially) do yet is keep track of her own money for when it comes to her own gas needing to be used and receipts. 

---

## 9. Demo

*Screenshots, a GIF, a video (under 2 min), or a live link. For automations, show the whole flow from trigger to result.*

Code:
1.
<img width="649" height="434" alt="image" src="https://github.com/user-attachments/assets/d5acdb0b-42d2-4693-8431-6075fb1f0073" />
2.
<img width="349" height="416" alt="image" src="https://github.com/user-attachments/assets/2a6f072b-f813-4f98-829e-b006f8e88d7d" />
3.
<img width="322" height="407" alt="image" src="https://github.com/user-attachments/assets/4be77d48-9e31-441c-99d8-107f3463cd12" />
4.
<img width="319" height="388" alt="image" src="https://github.com/user-attachments/assets/55b2cd81-2929-4761-8630-5ba2fe9926f2" />
5.
<img width="305" height="386" alt="image" src="https://github.com/user-attachments/assets/32aa742d-65e3-4aca-b397-1b1d8900ed0a" />
6.
<img width="304" height="211" alt="image" src="https://github.com/user-attachments/assets/9424477a-2457-4fa9-9dbd-b97a54aede38" />

How The Program Runs And Looks:
<img width="530" height="401" alt="image" src="https://github.com/user-attachments/assets/8ce0ade7-3abf-4833-83fa-96ca54ad4ced" />


---

## 10. Partner Feedback

**Date and format:** [12/13/2026 In Person]

- "That's quite amazing! You made it so I can even add the prices of products and the quantity as well?"
- "Thank you so much. I'm surprised you haven't gotten a job in the field yet."

**What worked:** The list worked perfectly and was able to be accessed with ease for my partner.
**What didn't / was confusing:** Setting up a separate list where discounts or tax play a part in pricing.
**What they'd want next:** She wanted the program to be more colorful but also help keep track of her other expenses like gas. 

---

## 11. Team *(pairs only)*

| Teammate | What I did (discovery, features, files) |
|---|---|
| | |

---

## 12. What We Learned

What I learned is how much code it takes for a product that sounds simple on paper can take time to fully type up and process. HTML seems like simple and understandable code mostly for the front-end aspect; however, I still need to learn more about the back-end. Along with understanding the JSON usage more so I can utilize more storage-like programs for future products. 
