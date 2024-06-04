# Technical documentation - Arneis

### Technologies used: NextJS, TailwindCSS, Neon (postgres), DaisyUI, Prisma

## API Documentation

### GET `/api/account`
### PATCH `/api/account`

### GET `/api/categories`

### GET `/api/checkout`
### POST `/api/checkout`
### DELETE `/api/checkout`
### PATCH `/api/checkout`

### GET `/api/contacts`
### POST `/api/contacts`
### DELETE `/api/contacts`

### GET `/api/materials`

### GET `/api/materials-products`

### GET `/api/my-orders`
### POST `/api/my-orders`

### GET `/api/orders`

### GET `/api/product`
### PUT `/api/product`
### POST `/api/product`
### DELETE `/api/product`

### GET `/api/products`


## Relational data schema

![Data schema](https://i.ibb.co/vXzJBQN/diagram-export-03-06-2024-10-15-24.png)

## DaisyUI Theme

```daisyui: {
    themes: [
      {
        lightMode: {
          primary: "#1f2937",
          secondary: "#b2b5b9",
          accent: "#f2f2f2",
          neutral: "#fefefe",
          "base-100": "#fefefe",
          info: "#0000ff",
          success: "#00ff00",
          warning: "#00ff00",
          error: "#ff0000",
        },
      },
      {
        darkMode: {
          primary: "#f2f2f2",
          secondary: "#85878c",
          accent: "#1c232e",
          neutral: "#1f2937",
          "base-100": "#1f2937",
          info: "#0000ff",
          success: "#00ff00",
          warning: "#00ff00",
          error: "#ff0000",
        },
      },
      "light",
      "dark",
    ],
  },
```

## NextJS Configuration

```
/** @type {import('next').NextConfig} */
const nextConfig = {
  images: {
    remotePatterns: [
      {
        protocol: "https",
        hostname: "**",
      },
    ],
  },
};

export default nextConfig;
```
