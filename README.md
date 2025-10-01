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

## 🎯 Key Implementation Details

### Dynamic Routing

Product pages use Next.js dynamic routes with static generation:
- Route: `/products/[id]`
- Static params generated at build time for all products
- 404 handling for invalid product IDs

### Open Graph Metadata

Each product page generates unique OG metadata using Next.js `generateMetadata`:
```typescript
export async function generateMetadata({ params }: ProductPageProps): Promise<Metadata> {
  const product = await getProduct(id);
  return {
    title: product.title,
    description: product.description,
    openGraph: {
      images: [product.image],
      // ... more metadata
    },
  };
}
```

### Image Optimization

All images use `next/image` with:
- Responsive sizing with `sizes` attribute
- Lazy loading (except above-the-fold images)
- Automatic format optimization
- Proper aspect ratios

### API Integration

- Server-side data fetching using Next.js fetch with ISR
- Revalidation period: 1 hour (3600 seconds)
- Error handling for failed requests
- Type-safe with TypeScript interfaces

## 🎨 Styling

- Tailwind CSS v4 with custom configuration
- Dark mode support via `prefers-color-scheme`
- Responsive breakpoints: mobile, tablet, desktop
- Modern UI with smooth transitions and hover effects

### Responsive Design

Breakpoints:
- Mobile: < 640px (1 column)
- Tablet: 640px - 1024px (2-3 columns)
- Desktop: > 1024px (4 columns)

## ⚡ Performance Features

- Static Site Generation (SSG) for product pages
- Incremental Static Regeneration (ISR)
- Image optimization and lazy loading
- Code splitting and route prefetching
- Efficient caching strategies
- Server Components for optimal performance

## 🔍 SEO & Social Sharing

The application includes comprehensive metadata for optimal SEO and social sharing:
- Dynamic page titles
- Meta descriptions
- Open Graph tags for Facebook/WhatsApp
- Twitter Card metadata
- Proper image alt texts

## 🐛 Error Handling

- Custom 404 page for invalid product IDs
- Error boundaries for runtime errors
- Loading states during data fetching
- Graceful error messages with retry options

## 📚 Best Practices Followed

✅ **App Router (Next.js 13+)**: Modern routing with layouts and server components  
✅ **Feature modules**: Scalable architecture for growing projects  
✅ **Barrel exports**: Clean, organized imports  
✅ **Type safety**: Full TypeScript coverage  
✅ **Separation of concerns**: Clear boundaries between UI, logic, and data  
✅ **Server components**: Leveraging React Server Components for performance  
✅ **Static generation**: Pre-rendering product pages with `generateStaticParams`  
✅ **Optimized images**: Using Next.js Image component  
✅ **Loading & error states**: Proper UX handling  

## 🔧 Adding New Features

To add a new feature to the project:

1. Create a new directory in `features/` (e.g., `features/cart/`)
2. Add subdirectories: `api/`, `components/`, `types/`
3. Create an `index.ts` barrel export
4. Add routes in `app/` if needed

Example structure:
```
features/cart/
├── api/
│   └── cart.api.ts
├── components/
│   ├── CartItem.tsx
│   └── CartSummary.tsx
├── types/
│   └── cart.types.ts
└── index.ts
```

Then import and use:
```typescript
import { CartItem, CartSummary } from "@/features/cart";
```

## 📄 License

This project is for demonstration purposes.

## 👨‍💻 Author

Built as a technical assessment for a Frontend Engineer position.