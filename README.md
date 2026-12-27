# `Galerie 'Art Works' d'exposition de déssins & peintures`

```
Architecture 3-tiers découpée en deux modules principaux (Client/Serveur) :

-> Backend (API REST Java 17 / Spring Boot / PostgreSQL)
com.kbo.artworks.api
├── ArtWorksApplication.java
├── config/
│   ├── CloudinaryConfig.java
│   ├── CorsConfig.java
│   └── WebConfig.java	
├── controller/
│   ├── ArtworkController.java
│   ├── ArtworkUploadController.java
│   └── HealthController.java
├── dto/
│   ├── Artwork.java
│   └── ArtworkCategory.java
├── dto/
│   ├── ArtworkCategory.java
│   ├── ArtworkRequest.java
│   ├── ArtworkResponse.java
│   ├── StoredMedia.java
│   └── UploadResponse.java
├── entity/
│   └── Gallery.java
├── exception/
│   └── .java
├── mapper/
│   └── ArtworkMapper.java
├── repository/
│   └── ArtworkRepository.java
└── service/
    ├── ArtworkService.java
    ├── CloudinaryStorageService.java
    ├── LocalStorageService.java
    └── StorageService.java

-> Frontend (Application React Vite / Material UI)
src/
├── components/
│   ├── shared/
│   ├── ArtworkCreateForm.tsx
│   ├── ArtworkDetailPage.tsx
│   ├── GalleryActionBar.tsx
│   ├── GalleryPage.tsx
│   ├── HomePage.tsx
│   ├── HorizontalArtworkStrip.tsx
│   └── LightboxChrome.tsx
├── hooks/
│   ├── useBackendHealth.ts
│   └── useCyclingGalleryBackdrop.ts
├── services/
│   └── apiService.tsx
├── utils/
│   ├── artworkHelpers.ts
│   ├── galleryGrouping.ts
│   └── media.ts
├── App.tsx
├── main.tsx
└── vite-env.d.ts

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


