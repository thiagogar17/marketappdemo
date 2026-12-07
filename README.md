# ML Pro Caption

Generador inteligente de publicaciones para Mercado Libre.

## 🚀 Quick Start

### 1. Instalar dependencias

```bash
cd "c:\Users\thiga\OneDrive\Desktop\primer app"
npm install
```

### 2. Configurar Supabase

1. Ve a [Supabase](https://supabase.com) y crea un nuevo proyecto
2. Copia las credenciales del proyecto
3. Edita `.env.local` con tus credenciales:

```
NEXT_PUBLIC_SUPABASE_URL=tu_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=tu_anon_key
```

### 3. Crear tablas en Supabase

En el SQL Editor de Supabase, ejecuta:

```sql
-- Tabla de perfiles de usuario
CREATE TABLE public.profiles (
  id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  email TEXT NOT NULL,
  full_name TEXT,
  is_pro BOOLEAN DEFAULT false,
  generations_used INTEGER DEFAULT 0,
  generations_limit INTEGER DEFAULT 8,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Tabla de publicaciones generadas
CREATE TABLE public.listings (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES public.profiles(id) ON DELETE CASCADE,
  product_input TEXT NOT NULL,
  generated_title TEXT NOT NULL,
  generated_description TEXT NOT NULL,
  generated_bullets TEXT[] NOT NULL,
  suggested_price TEXT NOT NULL,
  hashtags TEXT NOT NULL,
  photo_suggestions TEXT NOT NULL,
  category TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Habilitar Row Level Security
ALTER TABLE public.profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.listings ENABLE ROW LEVEL SECURITY;

-- Políticas RLS para perfiles
CREATE POLICY "Users can view own profile" ON public.profiles
  FOR SELECT USING (auth.uid() = id);

CREATE POLICY "Users can update own profile" ON public.profiles
  FOR UPDATE USING (auth.uid() = id);

CREATE POLICY "Users can insert own profile" ON public.profiles
  FOR INSERT WITH CHECK (auth.uid() = id);

-- Políticas RLS para listings
CREATE POLICY "Users can view own listings" ON public.listings
  FOR SELECT USING (auth.uid() = user_id);

CREATE POLICY "Users can insert own listings" ON public.listings
  FOR INSERT WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users can delete own listings" ON public.listings
  FOR DELETE USING (auth.uid() = user_id);

-- Configurar trigger para crear perfil automáticamente
CREATE OR REPLACE FUNCTION public.handle_new_user()
RETURNS TRIGGER AS $$
BEGIN
  INSERT INTO public.profiles (id, email, full_name)
  VALUES (NEW.id, NEW.email, NEW.raw_user_meta_data->>'full_name');
  RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

CREATE OR REPLACE TRIGGER on_auth_user_created
  AFTER INSERT ON auth.users
  FOR EACH ROW EXECUTE FUNCTION public.handle_new_user();
```

### 4. Correr la app

```bash
npm run dev
```

### 5. Abrir en navegador

Ve a `http://localhost:3000`

## 📋 Características

- ✅ Landing page atractiva con hero y beneficios
- ✅ Autenticación completa (email/password + Google)
- ✅ Dashboard con input de producto
- ✅ Botones de categorías rápidas
- ✅ Generación de publicación completa:
  - Título optimizado (máx 60 caracteres)
  - Descripción persuasiva (máx 5000 caracteres)
  - Lista de bullets (10 items)
  - Precio sugerido con margen
  - Hashtags
  - Sugerencia de fotos
- ✅ Sistema Freemium (8 generaciones gratis)
- ✅ Historial de publicaciones
- ✅ Botones de copiar y exportar TXT
- ✅ 100% mobile-friendly
- ✅ Diseño oscuro profesional

## 🛠️ Tech Stack

- Next.js 15 (App Router)
- TypeScript
- Tailwind CSS
- Supabase (Auth + Database)
- shadcn/ui
- lucide-react
- Framer Motion

## 📁 Estructura

```
/app
  /layout.tsx
  /page.tsx (landing)
  /globals.css
  /providers.tsx
  /auth
    /login/page.tsx
    /register/page.tsx
  /dashboard/page.tsx
  /api
    /generate/route.ts
/components/ui (shadcn components)
/lib
  /supabase.ts
  /types.ts
  /utils.ts
  /constants.ts
/hooks
  /use-auth.ts
  /use-generations.ts
```

## 📝 Notas

- El generador es mock (basado en reglas). En producción, reemplázalo con una API de IA real.
- Para activar Google OAuth, configura las credenciales en Supabase Dashboard > Authentication > Providers > Google.
- Para hacer usuarios PRO, cambia `is_pro` a `true` en la tabla de profiles manualmente o crea un panel de admin.

## License

MIT