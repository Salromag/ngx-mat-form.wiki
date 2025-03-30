# Getting Started with **NgxMatForm** 🚀  

## Installation 📦  
To start using **NgxMatForm**, install it via npm:  

```sh
npm install ngx-mat-form
```
Make sure you also have Angular Material installed if you haven't already:
```sh
ng add @angular/material
```
## Installation 📦  If you're using Standalone Components, import the necessary services in your main.ts:
```typescript
import { bootstrapApplication } from '@angular/platform-browser';
import { provideHttpClient } from '@angular/common/http';
import { importProvidersFrom } from '@angular/core';
import { AppComponent } from './app/app.component';
import { NgxMatFormModule } from 'ngx-mat-form';

bootstrapApplication(AppComponent, {
  providers: [
    provideHttpClient(),
    importProvidersFrom(NgxMatFormModule),
  ],
});

```