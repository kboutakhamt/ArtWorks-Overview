# `Galerie 'Art Works' d'exposition de déssins & peintures`

```
Architecture 3-tiers découpée en deux modules principaux (Client/Serveur) :

-> Backend (API REST Java 17 / Spring Boot / PostgreSQL)

com.kbo.artworks.api
├── ArtWorksApplication.java
├── config/ CloudinaryConfig.java, CorsConfig.java, WebConfig.java	
├── controller/ ArtworkController.java, ArtworkUploadController.java, HealthController.java
├── dto/ ArtworkCategory.java, ArtworkRequest.java, ArtworkResponse.java, StoredMedia.java, UploadResponse.java
├── entity/ Gallery.java
├── exception/ ArtWorkException.java, GlobalExceptionHandler.java
├── mapper/ ArtworkMapper.java
├── repository/ ArtworkRepository.java
└── service/ ArtworkService.java, CloudinaryStorageService.java, LocalStorageService.java, StorageService.java

-> Frontend (Application React Vite / Material UI)

src/
├── api/ ApiClientError.ts (+ .test.ts), parseApiError.ts (+ .test.ts)
├── components/ FeedbackSnackbar/ FeedbackSnackbar.tsx + .test.tsx
│ └── layout/ Footer.tsx, GalleryLayout.tsx, Header.tsx
├── features/
│ └── artworks/
│    ├── components/ ArtworkCreateForm.tsx, GalleryActionBar.tsx, HorizontalArtworkStrip.tsx, LightboxChrome.tsx
│    ├── hooks/ useCyclingGalleryBackdrop.ts
│    ├── pages/ GalleryPage.tsx (+ .test.tsx), ArtworkDetailPage.tsx (+ .test.tsx)
│    └── utils/ artworkHelpers.ts, galleryGrouping.ts
├── hooks/ useBackendHealth.ts
├── lib/ media.ts, apiError.ts # à fusionner/déprécier si doublon avec api/parseApiError.ts <<<
├── pages/ HomePage.tsx, MaintenancePage.tsx
├── services/ apiService.ts
└── test/ setup.ts
  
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


