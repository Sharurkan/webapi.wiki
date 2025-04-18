# Bonnes Pratiques RESTful & Clean Architecture (avec .NET 8)

## 📝 Titre du document
**Guide de bonnes pratiques pour une Web API en .NET 8**  
**Architecture : RESTful + SOLID + Clean Architecture**

**Auteur** : *Toi, le boss du backend* 🚀  
**Date** : Avril 2025

---

## ✨ Objectif

Regrouper les bonnes pratiques pour une API RESTful propre en .NET 8 avec une architecture SOLID/Clean, en particulier dans un contexte avec services, repositories et base de données (ex : DB2/400 via ODBC).

---

## 🔹 RESTful API : Bonnes Pratiques

### ✍️ Design des Routes

| Cas                    | Route RESTful recommandée               | Commentaire                     |
| ---------------------- | --------------------------------------- | ------------------------------- |
| Accès par ID primaire  | `GET /api/entities/123`                 | Standard REST                   |
| Accès par champ unique | `GET /api/entities?code=456`            | Meilleur que `/by-code/456`     |
| Recherches filtrées    | `GET /api/entities?region=FR&label=abc` | Combinaison flexible de filtres |
| Recherches complexes   | `POST /api/entities/search`             | Avec un corps JSON de critères  |

### 🔢 Verbes HTTP & Statuts

| Action           | Verbe  | Code HTTP    | Exemple de retour                       |
| ---------------- | ------ | ------------ | --------------------------------------- |
| Créer            | POST   | 201 Created  | `CreatedAtRoute(..., entityDto)`        |
| Lire (par ID)    | GET    | 200 OK / 404 | `return Ok(dto)` ou `return NotFound()` |
| Modifier total   | PUT    | 204 / 404    | `return NoContent()`                    |
| Modifier partiel | PATCH  | 204 / 404    | Idem                                    |
| Supprimer        | DELETE | 204 / 404    | `return NoContent()`                    |

### 🔒 Retour JSON

- Ne jamais exposer les entités du domaine directement
- Toujours mapper vers des **DTOs**

### ✅ Validation & Erreurs

- Utiliser `[ApiController]` pour validation auto
- Retourner des `400 BadRequest` explicites
- Ne pas utiliser `200` pour des erreurs logiques

---

## 🔹 Clean Architecture / SOLID

### ⚙️ Couches & Responsabilités

| Couche     | Rôle principal                                 | Retour recommandé             |
| ---------- | ---------------------------------------------- | ----------------------------- |
| Controller | Orchestration + HTTP                           | `IActionResult`               |
| Service    | Logique métier (validation, règles, contrôles) | `Task<bool>`, `Task<Entity?>`, `Result<T>` |
| Repository | Accès brut aux données (ODBC, SQL, ORM...)     | `Task<Entity?>`, `Task<int>`  |
| DTOs       | Entrée/Sortie API uniquement                   | N/A                           |
| Entities   | Représentation du domaine                      | Utilisée en interne           |

### 🔄 Mappage

- Utiliser AutoMapper ou un mapper manuel dans une couche à part

### 🎓 Retour des méthodes (bonne pratique)

| Action | Controller         | Service         | Repository     |
| ------ | ------------------ | --------------- | -------------- |
| GET    | `Ok(dto)` / `404`  | `Entity?` / `Result<T>` | `Entity?`      |
| POST   | `CreatedAtRoute()` | `int` / `Result<T>` | `int` / `Guid` |
| PUT    | `204` / `404`      | `bool` / `Result` | `bool`         |
| PATCH  | `204` / `404`      | `bool` / `Result` | `bool`         |
| DELETE | `204` / `404`      | `bool` / `Result` | `bool`         |

### ✅ Classe générique `Result<T>`

```csharp
public class Result<T>
{
    public bool IsSuccess { get; private set; }
    public string? ErrorMessage { get; private set; }
    public T? Data { get; private set; }

    public static Result<T> Success(T data) => new Result<T> { IsSuccess = true, Data = data };
    public static Result<T> Failure(string error) => new Result<T> { IsSuccess = false, ErrorMessage = error };
}
```

**Utilisation dans un service**
```csharp
public async Task<Result<UserDto>> GetByEmailAsync(string email)
{
    var user = await _repository.GetByEmailAsync(email);
    if (user == null)
        return Result<UserDto>.Failure("User not found");

    return Result<UserDto>.Success(_mapper.Map<UserDto>(user));
}
```

**Dans un contrôleur (RESTful)**
```csharp
[HttpGet]
public async Task<IActionResult> GetByEmail([FromQuery] string email)
{
    var result = await _userService.GetByEmailAsync(email);
    if (!result.IsSuccess)
        return NotFound(new { error = result.ErrorMessage });

    return Ok(result.Data);
}
```

---

📄 **Pied de page** :
> Document de référence pour projets RESTful en .NET 8 — Clean, testable & scalable.
> Partage librement dans ta team backend 🧠🔥
