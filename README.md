# Mini Storefront - Next.js E-commerce Application

A modern, responsive storefront built with Next.js 15, featuring dynamic product listings, detailed product pages, and optimized Open Graph metadata for social sharing. This project follows industry best practices with a scalable, feature-based architecture.

## 🚀 Features

- **Product Listing**: Browse all products from the Fake Store API on the homepage
- **Dynamic Routing**: Individual product pages with URL structure `/products/[id]`
- **Image Optimization**: All images use Next.js `next/image` component for optimal performance
- **Dynamic OG Metadata**: Each product page generates unique Open Graph metadata for social media previews (WhatsApp, Twitter, etc.)
- **Responsive Design**: Mobile-first design using Tailwind CSS v4
- **Server-Side Rendering**: Optimized with ISR (Incremental Static Regeneration) for better performance
- **Error Handling**: Proper 404 pages and error boundaries
- **Loading States**: Smooth loading indicators during data fetching
- **Dark Mode Support**: Automatic dark mode based on system preferences

## 🛠️ Tech Stack

- **Framework**: Next.js 15.5.4 (App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS v4
- **UI Components**: Custom components with modern design
- **API**: Fake Store API
- **Image Optimization**: Next.js Image component

## 📁 Project Architecture

This project follows a **feature-based architecture** with clear separation of concerns, making it scalable and maintainable.

```
src/
├── app/                                    # Next.js App Router (Pages & Routes)
│   ├── layout.tsx                         # Root layout with fonts & metadata
│   ├── page.tsx                           # Home page (product listing)
│   ├── loading.tsx                        # Root loading state
│   ├── error.tsx                          # Root error boundary
│   ├── globals.css                        # Global styles
│   └── products/[id]/                     # Dynamic product detail route
│       ├── page.tsx                       # Product detail page
│       ├── loading.tsx                    # Loading state
│       └── not-found.tsx                  # 404 page
│
├── components/                            # Reusable Components
│   ├── layout/                           # Layout components
│   │   ├── Header.tsx                   # Site header/navigation
│   │   └── index.ts                     # Barrel export
│   └── ui/                               # UI components
│       ├── LoadingSpinner.tsx           # Loading spinner component
│       └── index.ts                     # Barrel export
│
├── features/                              # Feature Modules
│   └── products/                         # Product feature
│       ├── api/
│       │   └── products.api.ts          # API calls to fetch products
│       ├── components/
│       │   └── ProductCard.tsx          # Product card component
│       ├── types/
│       │   └── product.types.ts         # Product type definitions
│       └── index.ts                     # Feature barrel export
│
└── lib/                                   # Shared Utilities
    └── constants.ts                      # App-wide constants
```

## 🎯 Architecture Principles

### 1. **Feature-Based Organization**
- Related functionality is grouped by feature (e.g., `features/products/`)
- Each feature contains its own API, components, and types
- Promotes scalability and maintainability
- Easy to add new features - just create a new feature module!

### 2. **Barrel Exports for Clean Imports**
Each major directory has an `index.ts` for cleaner imports:

```typescript
// Layout components
import { Header } from "@/components/layout";

// UI components
import { LoadingSpinner } from "@/components/ui";

// Product feature (all in one import!)
import { getProducts, getProduct, ProductCard, Product } from "@/features/products";

// App constants
import { APP_NAME, APP_DESCRIPTION } from "@/lib/constants";
```

### 3. **Component Categories**
- **Layout components** (`components/layout/`): Site-wide components like Header, Footer
- **UI components** (`components/ui/`): Reusable, generic components
- **Feature components** (`features/*/components/`): Domain-specific components tied to business logic

### 4. **App Router Structure**
- `app/` directory contains only routes, layouts, and page-level components
- Business logic is in `features/` or `lib/`
- Follows Next.js 13+ conventions with:
  - `page.tsx` for routes
  - `layout.tsx` for layouts
  - `loading.tsx` for loading states
  - `error.tsx` for error boundaries
  - `not-found.tsx` for 404 pages

### 5. **Type Safety**
- TypeScript interfaces in dedicated `types/` folders
- Strong typing across API calls and components
- Clear boundaries between data models

## 🚀 Getting Started

### Prerequisites

- Node.js 20+ installed
- npm or yarn package manager

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd test-task
```

2. Install dependencies:
```bash
npm install
```

3. Run the development server:
```bash
npm run dev
```

4. Open [http://localhost:3000](http://localhost:3000) in your browser

### Build for Production

```bash
npm run build
npm start
```

## 📄 License

This project is for demonstration purposes.

## 👨‍💻 Author

Built as a technical assessment for a Frontend Engineer position.