# 🍲 Mood Kitchen

**Pick your mood. Get a dish to cook. Save it as a card.**

Not sure what to cook? Tell Mood Kitchen how you feel and it suggests a home-style dish, with the cooking time, whether it is vegetarian, roughly how many calories it has and a short method. You can save the result as a picture, share it, or keep it in your favourites. A built-in calculator estimates how many calories you need each day.

**Live demo:** https://noor-e-eman206.github.io/mood-kitchen/

<!-- After you add a screenshot to this repo, remove the comment marks around the next line:
![Mood Kitchen screenshot](screenshot.png)
-->

## ✨ Features

- **Six moods:** Happy, Tired, Stressed, Cozy, Celebrating and Rushed. The page color changes with the mood.
- **Dish suggestions:** each mood has three dishes, with a friendly one-line message, cooking time, vegetarian or non-vegetarian label, approximate calories and a short method.
- **Filters:** "Vegetarian only" and "Under 30 minutes". If no dish in a mood fits the filters, it suggests one from another mood instead.
- **Show another dish:** shuffles to a different dish for the same mood.
- **Save card as picture:** draws the mood card on a canvas and downloads it as a 1080 x 1080 PNG.
- **Share:** uses the phone's share menu, or copies a ready-made message to the clipboard.
- **Favourites:** save dishes you like. They are stored on your own device.
- **Daily calorie calculator:** enter age, gender, height, weight, activity and goal to get a daily calorie estimate, your BMI and a rough meal split. The dish card then shows what percentage of your daily target that dish is.

## 🧭 How to use it

1. Tap a mood.
2. Optionally tick **Vegetarian only** or **Under 30 minutes**.
3. Read the dish, or tap **Show another dish**.
4. Save the card as a picture, share it, or add it to your favourites.
5. Scroll down to the calculator to see how the dish fits your day.

## 🍛 Moods and dishes

| Mood | Dishes |
|---|---|
| 😄 Happy | Chicken Biryani, Pakoras with Chutney, Gulab Jamun |
| 😴 Tired | Masoor Dal and Rice, Egg Fried Rice, Khichdi with Yogurt |
| 😣 Stressed | Chicken Karahi, Aloo Gobi, Chai and Paratha |
| 🌧️ Cozy | Daal Chawal, Chicken Corn Soup, Halwa Puri |
| 🎉 Celebrating | Mutton Pulao, Paneer Tikka, Kheer |
| ⚡ Rushed | Masala Omelette, Chana Chaat, Bread Sandwich Toastie |

## 🔢 How the calorie calculator works

1. It estimates your resting energy use (BMR) with the **Mifflin-St Jeor** formula:
   - Men: `10 x weight(kg) + 6.25 x height(cm) - 5 x age + 5`
   - Women: `10 x weight(kg) + 6.25 x height(cm) - 5 x age - 161`
2. It multiplies the result by an activity factor: 1.2 (mostly sitting), 1.375 (light walking), 1.55 (active most days) or 1.725 (very active).
3. It adjusts for your goal: -400 kcal to lose weight slowly, +300 kcal to gain slowly, or no change.
4. It never goes below 1,500 kcal a day for men or 1,200 for women.
5. BMI is weight divided by height in meters squared, and is shown only as a rough guide.

These are estimates for healthy adults, not medical advice. The calories per dish are approximate too. For a health condition, pregnancy or a big weight goal, speak to a doctor or dietitian.

## 🛠️ Built with

- HTML5, CSS3 and plain JavaScript (no frameworks, no build step)
- Canvas API for the downloadable mood card
- `localStorage` for favourites
- Web Share API for sharing
- Google Fonts (Bricolage Grotesque)

Everything lives in one file, `index.html`.

## ♿ Accessibility

- Buttons can be reached and used with the keyboard, and have a clear focus outline.
- The dish card and calculator results are announced to screen readers.
- Animations are turned off for people who prefer reduced motion.

## 💻 Run it on your computer

1. Download or clone this repo.
2. Double-click `index.html`. It opens in your browser. No install or server needed.

## 🌐 Put it online with GitHub Pages

1. Open the repo's **Settings > Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**, then select `main` and `/ (root)`.
3. Click **Save**. After a minute, the site appears at `https://YOUR-USERNAME.github.io/mood-kitchen/`.

## 🔒 Privacy

Nothing is sent anywhere. Favourites are saved only in your own browser, and the numbers you type into the calculator are not stored.
