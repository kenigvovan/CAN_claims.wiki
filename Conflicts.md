# Alliance Conflicts System

After creating an alliance, you can start using the **conflicts** feature.  
It allows alliances to declare wars, fight battles, and capture enemy cities.

---

## Declaring a Conflict

You can use the **Graphical User Interface (GUI)** or the command:

```bash
/a conflict declare [ALLIANCE_NAME]
````

to send a **conflict letter** to another alliance.

If the parameter `NEED_AGREE_FOR_CONFLICT` = `true`:

* The target alliance will receive a conflict letter;
* They can **accept** or **decline** it.

If `NEED_AGREE_FOR_CONFLICT` = `false`, a conflict instance is created **immediately**.

> Alliances with a **Neutral** status are protected from conflict declarations and **cannot** declare conflicts themselves.

---
<details> 
<summary>The "Send Conflict Letter" button.</summary>
<img src="https://github.com/user-attachments/assets/1a149ce0-097a-4daa-8b13-a31249dc0d54"  width="900" height="470">
</details> 
<details> 
<summary>Input field to select the target alliance.</summary>
<img src="https://github.com/user-attachments/assets/0f6ddf13-1c18-442d-b65e-5a49424fc66b"  width="900" height="470">
</details> 

---

## Active Conflict

When a conflict is active:

* Information about it appears in the **Conflict GUI** window.
* You can **attack citizens** of enemy cities, and they can **attack you back** — even on your own plots with PvP turned off.

---
<details> 
<summary>List of active conflict.</summary>
<img src="https://github.com/user-attachments/assets/54ff1784-5d8f-48df-b8fe-6bc4761f2ad7"  width="900" height="470">
</details> 
---

## Scheduling a Battle

To start a **battle**, you must select a **date and time**.
In the conflict description, you’ll see a **weekly list of time slots** (each slot is 30 minutes long).

* Click a button to propose a battle time.
* If `NEED_AGREE_FOR_WAR_RANGES` = `true`, both alliances must select a **common time** for the battle.
* If `false`, your selected interval will be confirmed immediately — regardless of your opponent’s choice.

> The *Suggested* section shows proposed intervals (currently your own choice — in the future, both yours and your opponent’s).
> The *Selected* section shows the **approved next battle interval** and displays the date of the upcoming battle above the scrollbar.

---
<details> 
<summary>List of 30-minute buttons.</summary>
<img src="https://github.com/user-attachments/assets/3cfd38a0-b8f3-4d3b-b42d-195c8451a105"  width="900" height="470">
</details> 
<details> 
<summary>Example of a selected interval.</summary>
<img src="https://github.com/user-attachments/assets/47719876-1e90-4eb4-bbf9-a2148da73f26"  width="900" height="470">
</details> 
---

## Capturing a City During Battle

During an active battle, you can **capture plots** of an enemy city using a **flag pole**.

### How to capture:

1. Find a **border plot** of the enemy city
   (at least one side of the plot must not be adjacent to another claimed plot of that city).
2. Place a **flag pole** on the border plot.
3. Use **cloth** on the flag pole to start the capture process.
4. Once it reaches the top, the contested plot is captured by the city of the player who placed the cloth.

> After the cloth is placed, the flag is reinforced against destruction by `FLAG_REINFORCEMENT_AMOUNT`.
> The number of active capture flags is limited by `MAX_AMOUNT_OF_CAPTURE_FLAGS_ACTIVE`.

---
<details> 
<summary>Place the flag pole in the city borders and right click with cloth.</summary>
<img src="https://github.com/user-attachments/assets/1fd45ec1-8f17-485f-9dc9-ebf392538eee"  width="900" height="470">
</details> 
<br>
> MAX_AMOUNT_OF_CAPTURE_FLAGS_ACTIVE - max amount of concurrent active flag poles <br>
> FLAG_REINFORCEMENT_AMOUNT - how many times defenders need to break flag to stop capturing <br>
> MINIMUM_DAYS_BETWEEN_BATTLES - minimum real days between battles <br>
> FLAG_CAPTURE_DURATION_SECONDS <br>
> WARRANGE_PER_ALLIANCE - how many ranges alliance can have in schedule <br>
> MIN_WARRANGE_DURATION_MINUTES<br>

