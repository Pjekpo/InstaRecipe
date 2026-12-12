# InstaRecipe

A Unity mobile app for finding recipes, built as my final year project at the University of Central Lancashire (February to April 2025).

> The complete app is on the [`UI-Setup`](https://github.com/Pjekpo/InstaRecipe/tree/UI-Setup) branch. `main` holds the earlier project and Firebase setup.

## Features

- **Sign up and log in** with email and password through Firebase Authentication, including email verification and clear error messages for problems such as a weak password or an email already in use.
- **Recipe search**: type a recipe name to search a Firebase Realtime Database of about 196 recipes. Matching is case-insensitive and shows the ingredients, cooking directions and a photo of the dish.
- **Screens**: landing page, register and login, home (search) and privacy policy, with scene navigation between them.

## Project structure (`UI-Setup` branch)

| Path | Purpose |
| --- | --- |
| `Assets/Scripts/Scripts/EPAuth.cs` | Email and password sign-up, login and email verification |
| `Assets/FirebaseSearch.cs` | Recipe search against the Realtime Database and image loading |
| `Assets/Scripts/Scripts/SceneManagerScript.cs`, `UIManager.cs` | Scene and panel navigation |
| `Assets/Scripts/recipies/core-data_recipe.csv/` | Source recipe dataset (name, image URL, ingredients, directions, nutrition) |
| `Assets/Scenes/` | `LANDING PAGE`, `REGISTERNLOGIN`, `HOME`, `PRIVACY POLICY` |

## Running it

1. Install **Unity 6** (`6000.0.37f1`) with Android Build Support.
2. Install [Git LFS](https://git-lfs.com/) before cloning, because scenes and assets are stored with LFS:
   ```bash
   git lfs install
   git clone -b UI-Setup https://github.com/Pjekpo/InstaRecipe.git
   ```
3. Open the folder in Unity Hub.
4. To use your own Firebase project, replace `google-services.json` with your own config, enable Email/Password sign-in and the Realtime Database in the Firebase console, and update the database URL in `Assets/FirebaseSearch.cs`.
5. Open the `LANDING PAGE` scene and press Play, or build for Android from **File > Build Profiles**.

## Tech

Unity 6, C#, Firebase Authentication, Firebase Realtime Database, TextMeshPro, UnityWebRequest, Universal Render Pipeline.

## Author

Praise Ekpo
