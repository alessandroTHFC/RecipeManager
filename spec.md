# Recipe Manager — Project Spec

## Overview
A Laravel admin application for managing recipes, built with Filament for the 
admin dashboard and Pest for testing. The application allows administrators to 
manage recipes, categories, ingredients, units of measurement and recipe steps.

---

## Stack
- Laravel 11
- Filament v3 (admin panel)
- Pest v3 (testing)
- MySQL
- Laravel Cloud (deployment)

---

## Setup Steps

### 1. Create Laravel Project
```bash
composer create-project laravel/laravel recipe-manager
cd recipe-manager
cp .env.example .env
php artisan key:generate
php artisan serve
```

### 2. Install Filament
```bash
composer require filament/filament:"^3.2" -W
php artisan filament:install --panels
php artisan make:filament-user
```
Panel ID: admin (default)
Admin dashboard accessible at: /admin

### 3. Install Pest
```bash
composer require pestphp/pest --dev -W
php artisan test
```
Note: pest:install command no longer exists in Pest v3. Run php artisan test directly.

---

## Database Schema

### categories
| Column     | Type    | Constraints          |
|------------|---------|----------------------|
| id         | bigint  | PK, auto increment   |
| name       | string  | required, unique     |
| created_at | timestamp |                    |
| updated_at | timestamp |                    |

### units
| Column     | Type    | Constraints          |
|------------|---------|----------------------|
| id         | bigint  | PK, auto increment   |
| name       | string  | required, unique     |
| created_at | timestamp |                    |
| updated_at | timestamp |                    |

Pre-populated values via seeder: grams, millilitres, litres, kilograms

### ingredients
| Column     | Type    | Constraints          |
|------------|---------|----------------------|
| id         | bigint  | PK, auto increment   |
| name       | string  | required, unique     |
| created_at | timestamp |                    |
| updated_at | timestamp |                    |

### recipes
| Column      | Type      | Constraints                        |
|-------------|-----------|------------------------------------|
| id          | bigint    | PK, auto increment                 |
| name        | string    | required                           |
| description | text      | nullable                           |
| prep_time   | integer   | nullable, in minutes               |
| cook_time   | integer   | nullable, in minutes               |
| servings    | integer   | nullable                           |
| difficulty  | enum      | easy, medium, hard                 |
| category_id | bigint    | FK → categories.id                 |
| created_at  | timestamp |                                    |
| updated_at  | timestamp |                                    |

### recipe_ingredient (pivot)
| Column        | Type    | Constraints                      |
|---------------|---------|----------------------------------|
| id            | bigint  | PK, auto increment               |
| recipe_id     | bigint  | FK → recipes.id, cascade delete  |
| ingredient_id | bigint  | FK → ingredients.id              |
| unit_id       | bigint  | FK → units.id                    |
| quantity      | string  | required                         |
| created_at    | timestamp |                                |
| updated_at    | timestamp |                                |

### steps
| Column      | Type      | Constraints                       |
|-------------|-----------|-----------------------------------|
| id          | bigint    | PK, auto increment                |
| recipe_id   | bigint    | FK → recipes.id, cascade delete   |
| order       | integer   | required                          |
| instruction | text      | required                          |
| created_at  | timestamp |                                   |
| updated_at  | timestamp |                                   |

---

## Eloquent Models

### Category
- fillable: name
- relationships:
  - hasMany Recipe

### Unit
- fillable: name
- relationships:
  - hasMany RecipeIngredient

### Ingredient
- fillable: name
- relationships:
  - belongsToMany Recipe through recipe_ingredient

### Recipe
- fillable: name, description, prep_time, cook_time, servings, difficulty, category_id
- casts: difficulty as enum
- relationships:
  - belongsTo Category
  - belongsToMany Ingredient through recipe_ingredient (pivot: quantity, unit_id)
  - hasMany Step (ordered by order column)

### RecipeIngredient (pivot model)
- table: recipe_ingredient
- fillable: recipe_id, ingredient_id, unit_id, quantity
- relationships:
  - belongsTo Recipe
  - belongsTo Ingredient
  - belongsTo Unit

### Step
- fillable: recipe_id, order, instruction
- relationships:
  - belongsTo Recipe

---

## Filament Resources

### CategoryResource
- Table columns: name
- Form fields: name (required text input)
- Simple CRUD

### UnitResource
- Table columns: name
- Form fields: name (required text input)
- Simple CRUD
- Note: values are pre-populated via seeder, this resource allows admin to manage them

### IngredientResource
- Table columns: name
- Form fields: name (required text input)
- Simple CRUD

### RecipeResource (primary resource)
- Table columns: name, category, difficulty, prep_time, cook_time, servings
- Form fields:
  - name (required text input)
  - description (textarea, nullable)
  - category_id (select from categories table)
  - difficulty (select: easy, medium, hard)
  - prep_time (numeric input, labelled "Prep Time (minutes)")
  - cook_time (numeric input, labelled "Cook Time (minutes)")
  - servings (numeric input)
  - Steps repeater:
    - instruction (textarea, required)
    - order managed automatically based on position
  - Ingredients repeater:
    - ingredient_id (select from ingredients table)
    - unit_id (select from units table)
    - quantity (text input, required)

---

## Dashboard Widgets

### StatsOverviewWidget
- Total number of recipes
- Total number of categories
- Most used category (category with the most recipes)

---

## Seeders

### UnitSeeder
Populates the units table with:
- grams
- millilitres
- litres
- kilograms

### DatabaseSeeder
Calls UnitSeeder on run.

---

## Tests (Pest)

### RecipeTest
- The recipe list page loads successfully
- A recipe can be created with valid data
- A recipe requires a name
- A recipe can be deleted
- RecipeIngredient pivot data is saved correctly with quantity and unit

### CategoryTest
- The category list page loads successfully
- A category can be created
- A category requires a name

### IngredientTest
- The ingredient list page loads successfully
- An ingredient can be created
- An ingredient requires a name

---

## Deployment

- Platform: Laravel Cloud
- Connect GitHub repo to Laravel Cloud
- Set environment variables: APP_KEY, DB_HOST, DB_PORT, DB_DATABASE, DB_USERNAME, DB_PASSWORD
- Run after deploy:
  - php artisan migrate
  - php artisan db:seed --class=UnitSeeder

---

## AI Prompts Log
See ai-prompts.md for a full log of all Claude prompts used during the build,
including what was accepted, changed, and corrected.