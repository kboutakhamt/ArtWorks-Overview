# `Galerie 'Art Works' d'exposition de déssins & peintures`

```
Architecture 3-tiers découpée en deux modules principaux (Client/Serveur) :

Arborescence structurée selon les bonnes pratiques Spring Boot et React (Feature-based architecture):

-> Backend

com.kbo.artworks.api
+-- ArtWorksApplication.java
+-- config/
¦   +-- CloudinaryConfig.java
¦   +-- CorsConfig.java
¦   +-- WebConfig.java
+-- controller/
¦   +-- ArtworkController.java
¦   +-- ArtworkUploadController.java
¦   +-- HealthController.java
+-- dto/
¦   +-- request/
¦   ¦   +-- ArtworkRequest.java
¦   +-- response/
¦       +-- ApiErrorResponse.java
¦       +-- ArtworkResponse.java
¦       +-- UploadResponse.java
+-- entity/
¦   +-- Artwork.java               # (ou Gallery.java renommé pour matcher le repository)
¦   +-- enums/
¦       +-- ArtworkCategory.java   # Déplacé depuis dto/
+-- exception/
¦   +-- ArtWorkException.java
¦   +-- GlobalExceptionHandler.java
+-- mapper/
¦   +-- ArtworkMapper.java
+-- repository/
¦   +-- ArtworkRepository.java
+-- service/
    +-- ArtworkService.java
    +-- storage/
        +-- StorageService.java
        +-- StoredMedia.java       # Déplacé depuis dto/ (objet interne de service)
        +-- CloudinaryStorageService.java
        +-- LocalStorageService.java

-> Frontend

src/
+-- api/                           # Toute la couche réseau et gestion d'erreurs HTTP
¦   +-- apiClient.ts               # (Anciennement services/apiService.ts)
¦   +-- ApiClientError.ts
¦   +-- ApiClientError.test.ts
¦   +-- parseApiError.ts           # Fusionné avec l'ancien lib/apiError.ts
¦   +-- parseApiError.test.ts
+-- components/                    # Composants UI transverses / génériques
¦   +-- feedback/
¦   ¦   +-- FeedbackSnackbar.tsx
¦   ¦   +-- FeedbackSnackbar.test.tsx
¦   +-- layout/                    # Remonté au bon niveau (hors de FeedbackSnackbar)
¦       +-- Footer.tsx
¦       +-- GalleryLayout.tsx
¦       +-- Header.tsx
+-- features/
¦   +-- artworks/                  # Domaine métier "Artworks" autonome
¦       +-- components/
¦       ¦   +-- ArtworkCreateForm.tsx
¦       ¦   +-- GalleryActionBar.tsx
¦       ¦   +-- HorizontalArtworkStrip.tsx
¦       ¦   +-- LightboxChrome.tsx
¦       +-- hooks/
¦       ¦   +-- useCyclingGalleryBackdrop.ts
¦       +-- pages/
¦       ¦   +-- ArtworkDetailPage.tsx
¦       ¦   +-- ArtworkDetailPage.test.tsx
¦       ¦   +-- GalleryPage.tsx
¦       ¦   +-- GalleryPage.test.tsx
¦       +-- utils/
¦           +-- artworkHelpers.ts
¦           +-- galleryGrouping.ts
¦   +-- auth/                  # Domaine métier "Artworks" autonome
¦       +-- api/
¦       ¦   +-- authClient.ts
¦       +-- components/
¦       ¦   +-- ProtectedRoute.tsx
¦       +-- pages/
¦       ¦   +-- AuthCallbackPage.tsx
+-- hooks/                         # Hooks globaux
¦   +-- useBackendHealth.ts
+-- lib/                           # Utilitaires purs et helpers techniques
¦   +-- media.ts
+-- pages/                         # Pages globales hors domaine spécifique
¦   +-- HomePage.tsx
¦   +-- MaintenancePage.tsx
+-- test/                          # Configuration globale de test (Vitest/Jest)
    +-- setup.ts

  
```
## `Prérequis`

```
Backend
- Java 17
- Spring Boot 3.5
- Flyway 11.7.2
- JUnit/Mockito 5.17
- Log4j 2.24

Bases de données
- PostgreSQL 16

Frontend
- React 19
- Lucide-react 1.54
- Material UI 9.5

```
## `Démo Production`

[Démo Production sur Vercel](https://artworks.kboutakhamt.vercel.app/)

## `Auteur`

[Khalid BOUTAKHAMT](kboutakhamt@gmail.com)


