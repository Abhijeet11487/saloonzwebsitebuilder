# Reference: Content Collections (Data Models & Types)

Aligned with Section 11 of the V3 PRD. These strict TypeScript definitions prevent AI hallucination and ensure safe data mapping into the UI.

## 1. Services
```typescript
type Service = {
  id: string;
  name: string;
  category: string;
  description: string;
  price: number;
  duration: string; // e.g., "60 min"
  image: string;    // Path to AVIF/WebP
  featured: boolean;
}
```

## 2. Team
```typescript
type TeamMember = {
  id: string;
  name: string;
  role: string;
  bio: string;
  image: string;
  specialties: string[];
}
```

## 3. Testimonials
```typescript
type Testimonial = {
  id: string;
  client_name: string;
  rating: number; // 1-5
  content: string;
  platform: 'Google' | 'Yelp' | 'Direct';
  date: Date;
}
```

## 4. Promotions
```typescript
type Promotion = {
  id: string;
  title: string;
  offer_details: string;
  expiry_date: Date;
  active: boolean;
}
```

## 5. Site Configuration (Contact & Nav)
```typescript
type SiteConfig = {
  phone: string;
  email: string;
  address: string;
  hours: Record<string, string>; // e.g., { "Monday": "9AM - 5PM" }
  google_maps_embed_url?: string;
}
```
