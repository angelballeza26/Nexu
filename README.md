
import React, { useState, useEffect, useRef } from 'react';
import { motion, AnimatePresence } from 'framer-motion';
import { 
  ShoppingBag, X, Plus, Minus, ArrowRight, ChevronRight, ShieldCheck, 
  Truck, Star, CreditCard, CheckCircle2, ChevronLeft, Menu, Zap, 
  Layout, MousePointer2, Type, Layers, Monitor, Smartphone, 
  RefreshCw, Eye, Globe, Sparkles, Loader2, MapPin, Phone, 
  MessageCircle, Clock, Users, Briefcase, BarChart3, MessageSquare, 
  Send, Ticket, History, Building2, Instagram, Linkedin, Search, 
  Award, Target, Rocket, Facebook, ExternalLink
} from 'lucide-react';

// --- CONFIGURACIÓN DE NÚCLEO Y API ---
const apiKey = ""; // La clave se proporciona en el entorno de ejecución
const TRANSITION = { duration: 0.8, ease: [0.22, 1, 0.36, 1] };
const SPRING = { type: "spring", stiffness: 300, damping: 30 };

// --- MOTOR DE IA GEMINI (CON RETRY LOGIC) ---
const callGemini = async (prompt, systemInstruction = "") => {
  let delay = 1000;
  for (let i = 0; i < 5; i++) {
    try {
      const response = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          contents: [{ parts: [{ text: prompt }] }],
          systemInstruction: { parts: [{ text: systemInstruction }] },
          generationConfig: { 
            responseMimeType: "application/json",
            temperature: 0.7 
          }
        })
      });
      if (!response.ok) throw new Error("API Limit");
      const result = await response.json();
      const text = result.candidates?.[0]?.content?.parts?.[0]?.text;
      return JSON.parse(text || "{}");
    } catch (error) {
      if (i === 4) return { error: true, tagline: "Innovación para tu negocio." };
      await new Promise(r => setTimeout(r, delay));
      delay *= 2;
    }
  }
};

// --- COMPONENTES UI REUTILIZABLES ---

const FadeIn = ({ children, delay = 0, y = 20 }) => (
  <motion.div 
    initial={{ opacity: 0, y }} 
    whileInView={{ opacity: 1, y: 0 }} 
    viewport={{ once: true }} 
    transition={{ ...TRANSITION, delay }}
  >
    {children}
  </motion.div>
);

const SectionTitle = ({ title, subtitle, align = "center" }) => (
  <div className={`mb-16 ${align === "center" ? "text-center" : "text-left"}`}>
    <motion.span 
      initial={{ opacity: 0, tracking: "0.5em" }}
      whileInView={{ opacity: 1, tracking: "0.2em" }}
      className="text-[10px] font-bold uppercase text-blue-600 mb-4 block"
    >
      {subtitle}
    </motion.span>
    <motion.h2 
      initial={{ opacity: 0, y: 20 }}
      whileInView={{ opacity: 1, y: 0 }}
      className="text-4xl md:text-6xl font-black tracking-tighter"
    >
      {title}
    </motion.h2>
  </div>
);

// --- COMPONENTE: NAVBAR GLOBAL ---
const Navbar = ({ setPage, currentPage }) => {
  const [scrolled, setScrolled] = useState(false);
  useEffect(() => {
    const handle = () => setScrolled(window.scrollY > 50);
    window.addEventListener('scroll', handle);
    return () => window.removeEventListener('scroll', handle);
  }, []);

  const links = [
    { id: 'HOME', label: 'Inicio' },
    { id: 'CATALOG', label: 'Catálogo' },
    { id: 'SIMULATIONS', label: 'Estudio IA' },
    { id: 'PRICING', label: 'Precios' },
    { id: 'CONTACT', label: 'Contacto' }
  ];

  return (
    <nav className={`fixed top-0 w-full z-[1000] transition-all duration-500 ${scrolled || currentPage !== 'HOME' ? 'bg-white/90 border-b border-gray-100 py-3 shadow-sm' : 'bg-transparent py-6'} backdrop-blur-xl`}>
      <div className="max-w-[1200px] mx-auto px-6 flex justify-between items-center">
        <div onClick={() => setPage('HOME')} className="text-2xl font-black tracking-tighter cursor-pointer flex items-center gap-2 group">
          <div className="w-8 h-8 bg-black rounded-lg flex items-center justify-center text-white text-[10px] group-hover:rotate-12 transition-transform">N</div>
          <span>NEXUS.</span>
        </div>
        
        <div className="hidden lg:flex items-center gap-10">
          {links.map(link => (
            <button 
              key={link.id} 
              onClick={() => setPage(link.id)}
              className={`text-[11px] font-bold uppercase tracking-widest transition-all hover:text-blue-600 ${currentPage === link.id ? 'text-blue-600' : 'text-gray-400'}`}
            >
              {link.label}
              {currentPage === link.id && <motion.div layoutId="nav-line" className="h-[2px] bg-blue-600 mt-1" />}
            </button>
          ))}
        </div>

        <button 
          onClick={() => setPage('CONTACT')}
          className="bg-black text-white px-6 py-2.5 rounded-full text-[10px] font-bold uppercase tracking-widest hover:scale-105 active:scale-95 transition-all shadow-xl shadow-black/10"
        >
          Solicitar Presupuesto
        </button>
      </div>
    </nav>
  );
};

// --- DEMOS DEL CATÁLOGO ---

// 1. E-COMMERCE (FULL EXPERIENCE)
const ECommerceDemo = () => {
  const [cart, setCart] = useState([]);
  const [isCartOpen, setIsCartOpen] = useState(false);
  const products = [
    { id: 1, n: "Nexus Core Headset", p: 299, img: "https://images.unsplash.com/photo-1505740420928-5e560c06d30e?w=600" },
    { id: 2, n: "Titanium Series Watch", p: 450, img: "https://images.unsplash.com/photo-1523275335684-37898b6baf30?w=600" },
    { id: 3, n: "Vision Pro Lamp", p: 189, img: "https://images.unsplash.com/photo-1534073828943-f801091bb18c?w=600" }
  ];

  const addToCart = (p) => {
    setCart(prev => {
      const exists = prev.find(i => i.id === p.id);
      if (exists) return prev.map(i => i.id === p.id ? {...i, qty: i.qty + 1} : i);
      return [...prev, {...p, qty: 1}];
    });
    setIsCartOpen(true);
  };

  return (
    <div className="bg-white min-h-screen pt-20">
      <nav className="p-6 border-b flex justify-between items-center sticky top-14 bg-white/80 backdrop-blur-md z-[100]">
        <span className="font-black text-xs uppercase tracking-widest text-blue-600">Premium Store</span>
        <button onClick={() => setIsCartOpen(true)} className="relative p-2 hover:bg-gray-100 rounded-full transition-all">
          <ShoppingBag size={20}/>
          {cart.length > 0 && <span className="absolute top-0 right-0 bg-black text-white text-[8px] font-bold w-4 h-4 rounded-full flex items-center justify-center">{cart.reduce((a,b)=>a+b.qty, 0)}</span>}
        </button>
      </nav>

      <AnimatePresence>
        {isCartOpen && (
          <motion.div initial={{ x: '100%' }} animate={{ x: 0 }} exit={{ x: '100%' }} transition={SPRING} className="fixed right-0 top-0 h-full w-full max-w-sm bg-white shadow-2xl z-[2000] p-8 flex flex-col border-l">
            <div className="flex justify-between items-center mb-10"><h3 className="font-bold uppercase tracking-widest text-xs">Tu Bolsa de Compra</h3><button onClick={()=>setIsCartOpen(false)}><X/></button></div>
            <div className="flex-1 overflow-y-auto space-y-6">
               {cart.length === 0 ? <p className="text-center text-gray-300 py-20 uppercase text-[10px] font-bold">Carrito vacío</p> : cart.map(i => (
                 <div key={i.id} className="flex gap-4 border-b pb-4 items-center">
                    <img src={i.img} className="w-16 h-16 rounded-xl object-contain bg-gray-50" />
                    <div className="flex-1"><h4 className="text-[10px] font-bold uppercase">{i.n}</h4><p className="text-xs text-gray-400">${i.p} x {i.qty}</p></div>
                    <button onClick={()=>setCart(cart.filter(x=>x.id!==i.id))} className="text-gray-300 hover:text-red-500"><Minus size={14}/></button>
                 </div>
               ))}
            </div>
            <div className="pt-8 border-t space-y-4">
              <div className="flex justify-between font-black"><span>TOTAL</span><span>${cart.reduce((a,b)=>a+(b.p*b.qty),0)}</span></div>
              <button className="w-full py-4 bg-blue-600 text-white rounded-2xl font-bold uppercase text-[10px] tracking-widest shadow-xl shadow-blue-100 hover:bg-blue-700">Completar Pedido</button>
            </div>
          </motion.div>
        )}
      </AnimatePresence>

      <section className="py-24 px-6 max-w-7xl mx-auto grid grid-cols-1 md:grid-cols-3 gap-12">
        {products.map((p, idx) => (
          <FadeIn key={p.id} delay={idx * 0.1}>
            <div className="group bg-[#f8f9fa] rounded-[40px] p-10 flex flex-col items-center transition-all hover:bg-white hover:shadow-2xl border border-transparent hover:border-blue-50">
              <div className="aspect-square w-full mb-8 overflow-hidden rounded-3xl">
                <img src={p.img} className="w-full h-full object-contain mix-blend-multiply group-hover:scale-110 transition-transform duration-700" />
              </div>
              <span className="text-[9px] font-bold text-blue-500 uppercase tracking-widest mb-2">Producto Destacado</span>
              <h4 className="text-2xl font-black tracking-tight mb-2 uppercase">{p.n}</h4>
              <p className="text-gray-400 font-bold mb-8">${p.p}</p>
              <button onClick={() => addToCart(p)} className="w-full py-4 bg-black text-white rounded-full font-bold uppercase text-[10px] tracking-widest opacity-0 group-hover:opacity-100 transform translate-y-4 group-hover:translate-y-0 transition-all">Añadir a la bolsa</button>
            </div>
          </FadeIn>
        ))}
      </section>
    </div>
  );
};

// 2. NEGOCIO LOCAL (CONVERSIÓN DIRECTA)
const LocalDemo = () => (
  <div className="bg-white min-h-screen pt-14">
    <section className="h-[75vh] relative flex items-center justify-center overflow-hidden">
      <img src="https://images.unsplash.com/photo-1556740734-7f95ac26e38b?w=1600" className="absolute inset-0 w-full h-full object-cover opacity-60 grayscale" />
      <div className="absolute inset-0 bg-gradient-to-t from-white via-white/20 to-transparent" />
      <div className="z-10 text-center px-6">
        <FadeIn>
          <span className="text-[10px] font-bold uppercase tracking-[0.5em] text-blue-600 mb-8 block">Confianza & Calidad Regional</span>
          <h2 className="text-6xl md:text-9xl font-black tracking-tighter mb-8">El mejor servicio, <br /> cerca de ti.</h2>
          <div className="flex flex-col md:flex-row justify-center gap-4">
             <button className="bg-blue-600 text-white px-10 py-5 rounded-full font-black uppercase text-[10px] tracking-widest shadow-2xl shadow-blue-200 flex items-center justify-center gap-3">
               Contactar por WhatsApp <MessageCircle size={18}/>
             </button>
             <button className="bg-white text-black border-2 border-black px-10 py-5 rounded-full font-black uppercase text-[10px] tracking-widest">
               Ver Horarios
             </button>
          </div>
        </FadeIn>
      </div>
    </section>
    
    <section className="py-32 px-6 max-w-7xl mx-auto grid grid-cols-1 md:grid-cols-2 gap-20 items-center">
       <div className="space-y-12">
          <h3 className="text-5xl font-black tracking-tight leading-none uppercase">Visítanos hoy <br /> mismo.</h3>
          <p className="text-xl text-gray-500 leading-relaxed">No agendes citas en sistemas complicados. Háblanos directamente y te atenderemos con la calidad que nos caracteriza.</p>
          <div className="grid grid-cols-1 gap-6">
             <div className="flex gap-6 items-center p-6 bg-gray-50 rounded-[30px] border border-gray-100 hover:border-blue-200 transition-colors">
                <div className="w-12 h-12 bg-blue-100 text-blue-600 rounded-2xl flex items-center justify-center"><MapPin/></div>
                <div><p className="font-bold text-sm uppercase">Ubicación</p><p className="text-xs text-gray-500">Calle Morelos #123, Centro Histórico</p></div>
             </div>
             <div className="flex gap-6 items-center p-6 bg-gray-50 rounded-[30px] border border-gray-100 hover:border-blue-200 transition-colors">
                <div className="w-12 h-12 bg-blue-100 text-blue-600 rounded-2xl flex items-center justify-center"><Phone/></div>
                <div><p className="font-bold text-sm uppercase">Teléfono Directo</p><p className="text-xs text-gray-500">+52 (55) 1234 5678</p></div>
             </div>
          </div>
       </div>
       <div className="h-[500px] bg-[#f0f4f8] rounded-[50px] overflow-hidden relative border-8 border-white shadow-2xl group">
          <div className="absolute inset-0 bg-[radial-gradient(#cbd5e1_1px,transparent_1px)] [background-size:24px_24px] opacity-40" />
          <div className="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 flex flex-col items-center">
             <motion.div animate={{ y: [0, -15, 0] }} transition={{ repeat: Infinity, duration: 2.5 }} className="text-blue-600 mb-4"><MapPin size={64} fill="white" /></motion.div>
             <span className="bg-white px-6 py-3 rounded-full shadow-2xl font-black text-[10px] uppercase tracking-widest group-hover:scale-110 transition-transform">Encuéntranos en Google Maps</span>
          </div>
          <div className="absolute bottom-6 right-6 flex gap-2">
             <div className="w-10 h-10 bg-white rounded-full flex items-center justify-center shadow-lg"><ExternalLink size={16}/></div>
          </div>
       </div>
    </section>
  </div>
);

// 3. EMPRESARIAL (AUTORIDAD CORPORATIVA)
const EnterpriseDemo = () => (
  <div className="bg-[#050505] text-white min-h-screen pt-14">
    <section className="py-40 px-6 text-center relative overflow-hidden">
       <div className="absolute inset-0 bg-[radial-gradient(circle_at_center,_#111_0%,_transparent_70%)] opacity-50" />
       <FadeIn>
         <span className="text-blue-500 font-bold uppercase tracking-[0.6em] text-[10px] mb-8 block">Strategic Authority</span>
         <h2 className="text-6xl md:text-[120px] font-black tracking-tighter leading-[0.85] mb-12">Solidez <br /> Global.</h2>
         <p className="text-xl text-gray-500 max-w-xl mx-auto mb-16 font-medium">Consolidamos la presencia digital de instituciones que definen el mercado.</p>
         <div className="flex justify-center gap-6">
            <button className="px-12 py-5 bg-white text-black rounded-full font-black uppercase text-[10px] tracking-widest hover:scale-105 transition-transform">Firma Corporativa</button>
            <button className="px-12 py-5 border border-white/20 rounded-full font-black uppercase text-[10px] tracking-widest hover:bg-white/5">Portafolio</button>
         </div>
       </FadeIn>
    </section>

    <section className="py-32 px-6 max-w-7xl mx-auto grid grid-cols-1 md:grid-cols-4 gap-8 mb-20 text-center border-t border-white/10 pt-24">
       {[
         { v: "20+", l: "Años de Éxito" },
         { v: "500+", l: "Proyectos Activos" },
         { v: "15", l: "Premios Globales" },
         { v: "100%", l: "Compromiso" }
       ].map((s, i) => (
         <div key={i} className="space-y-2">
            <div className="text-5xl font-black tracking-tighter text-white">{s.v}</div>
            <div className="text-[9px] font-bold uppercase tracking-widest text-gray-500">{s.l}</div>
         </div>
       ))}
    </section>

    <section className="py-32 px-6 max-w-7xl mx-auto">
       <div className="bg-white/5 rounded-[60px] p-20 border border-white/10 backdrop-blur-3xl flex flex-col lg:flex-row gap-20 items-center overflow-hidden relative">
          <div className="absolute top-[-50px] right-[-50px] opacity-10"><Building2 size={300} /></div>
          <div className="lg:w-1/2 space-y-10 relative z-10">
             <h3 className="text-5xl font-black tracking-tighter uppercase leading-none">Nuestra <br /> Misión.</h3>
             <p className="text-lg text-gray-400 font-medium leading-relaxed italic">"En Nexus, no construimos sitios; diseñamos la infraestructura digital necesaria para que su empresa lidere en la era de la IA."</p>
             <div className="flex gap-4">
                <div className="p-4 bg-white/5 rounded-3xl border border-white/10"><Users size={24} className="text-blue-500"/></div>
                <div><h5 className="font-bold text-sm uppercase">Equipo Élite</h5><p className="text-xs text-gray-500">Expertos senior en cada área.</p></div>
             </div>
          </div>
          <div className="lg:w-1/2 grid grid-cols-2 gap-4">
             {[1,2,3,4].map(i => <div key={i} className="aspect-video bg-white/5 rounded-3xl border border-white/10 hover:bg-white/10 transition-colors" />)}
          </div>
       </div>
    </section>
  </div>
);

// --- PÁGINA: ESTUDIO IA ---
const SimulationsPage = () => {
  const [business, setBusiness] = useState("");
  const [aiResult, setAiResult] = useState(null);
  const [loading, setLoading] = useState(false);

  const generateStyle = async () => {
    if (!business) return;
    setLoading(true);
    const system = `Eres un Director Creativo Premium. Analiza el tipo de negocio y devuelve un JSON con: 
    'tagline' (eslogan de máximo impacto emocional), 
    'vibe' (estilo visual en 2 palabras), 
    'primaryColor' (un hex code elegante), 
    'fontType' (serif o sans), 
    'keyAdvice' (un consejo de oro para vender más en este nicho).`;
    
    const res = await callGemini(`Tipo de negocio: ${business}`, system);
    setAiResult(res);
    setLoading(false);
  };

  return (
    <div className="pt-32 pb-24 px-6 min-h-screen bg-[#f9fafb]">
      <div className="max-w-[1200px] mx-auto">
        <SectionTitle title="Tu Marca Potenciada por IA" subtitle="Experimento Creativo" />
        
        <div className="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
          <div className="lg:col-span-5 bg-white p-12 rounded-[50px] shadow-sm border border-gray-100">
            <h3 className="text-xl font-black mb-8 uppercase tracking-tight italic">Define tu Negocio</h3>
            <p className="text-sm text-gray-500 mb-10 leading-relaxed font-medium">Cuéntanos brevemente qué vendes o qué servicio ofreces. Nuestra IA diseñará una estrategia visual inmediata para ti.</p>
            <div className="space-y-6">
              <input 
                value={business}
                onChange={e => setBusiness(e.target.value)}
                placeholder="Ej: Salón de belleza en Polanco, Consultoría legal..."
                className="w-full p-6 bg-gray-50 rounded-3xl border-none outline-none focus:ring-2 ring-blue-100 text-lg font-medium"
              />
              <button 
                onClick={generateStyle}
                disabled={loading}
                className="w-full py-6 bg-black text-white rounded-3xl font-black text-[10px] uppercase tracking-[0.4em] flex items-center justify-center gap-4 hover:bg-blue-600 transition-all shadow-xl shadow-blue-100"
              >
                {loading ? <Loader2 className="animate-spin" /> : <Sparkles size={18} />} 
                Diseñar Identidad
              </button>
            </div>
          </div>

          <div className="lg:col-span-7 bg-white rounded-[50px] border-[12px] border-gray-50 min-h-[600px] flex flex-col items-center justify-center p-16 text-center shadow-2xl relative overflow-hidden">
             <AnimatePresence mode="wait">
               {aiResult ? (
                 <motion.div key="result" initial={{ opacity: 0, scale: 0.95 }} animate={{ opacity: 1, scale: 1 }} className="z-10 w-full">
                    <motion.div 
                      className={`text-4xl md:text-7xl font-black mb-10 leading-none tracking-tighter ${aiResult.fontType === 'serif' ? 'font-serif italic' : 'uppercase'}`} 
                      style={{ color: aiResult.primaryColor }}
                    >
                      {aiResult.tagline}
                    </motion.div>
                    <div className="flex flex-wrap justify-center gap-4 mb-16 uppercase text-[9px] font-black tracking-widest">
                       <span className="px-6 py-2 bg-gray-100 rounded-full">{aiResult.vibe}</span>
                       <span className="px-6 py-2 bg-blue-600 text-white rounded-full">Conversión Optimizada</span>
                    </div>
                    <div className="bg-gray-50 p-10 rounded-[40px] text-left border border-gray-100 shadow-inner">
                       <h5 className="font-bold text-[10px] mb-4 uppercase tracking-widest text-blue-600 flex items-center gap-2">
                         <Target size={14}/> Consejo del Director Creativo
                       </h5>
                       <p className="text-gray-500 font-serif text-lg leading-relaxed italic">"{aiResult.keyAdvice}"</p>
                    </div>
                 </motion.div>
               ) : (
                 <div key="placeholder" className="text-gray-200 flex flex-col items-center gap-8">
                    <div className="p-8 bg-gray-50 rounded-full"><Monitor size={100} strokeWidth={1} /></div>
                    <p className="font-black uppercase tracking-[0.5em] text-[10px]">Listo para el Renderizado</p>
                 </div>
               )}
             </AnimatePresence>
             <div className="absolute inset-0 opacity-[0.03] pointer-events-none bg-[url('https://grainy-gradients.vercel.app/noise.svg')]" />
          </div>
        </div>
      </div>
    </div>
  );
};

// --- APP PRINCIPAL ---
export default function App() {
  const [page, setPage] = useState('HOME');
  const [activeCatalog, setActiveCatalog] = useState('MAIN');

  // Router de vistas del catálogo
  const renderCatalogView = () => {
    switch(activeCatalog) {
      case 'ECOM': return <ECommerceDemo />;
      case 'LOCAL': return <LocalBusinessDemo />;
      case 'CORP': return <EnterpriseDemo />;
      default: return (
        <div className="pt-32 pb-24 px-6 max-w-6xl mx-auto">
          <SectionTitle title="Muestrario de Alta Gama" subtitle="Simulaciones Reales" />
          <div className="grid grid-cols-1 md:grid-cols-3 gap-8">
             {[
               { id: 'ECOM', t: 'Venta Directa', d: 'Perfecto para vender tus productos 24/7 de forma profesional.', c: 'bg-blue-600', i: <ShoppingBag/> },
               { id: 'LOCAL', t: 'Negocio Local', d: 'Diseñado para que te encuentren, confíen en ti y te llamen hoy mismo.', c: 'bg-green-600', i: <MapPin/> },
               { id: 'CORP', t: 'Corporativo', d: 'Autoridad institucional para empresas que buscan escala global.', c: 'bg-black', i: <Building2/> }
             ].map(d => (
               <motion.div 
                key={d.id} 
                onClick={()=>setActiveCatalog(d.id)} 
                whileHover={{ y: -15 }}
                className="bg-white p-12 rounded-[50px] shadow-sm border border-gray-100 cursor-pointer hover:shadow-2xl transition-all group flex flex-col justify-between h-[450px]"
               >
                  <div className={`w-16 h-16 ${d.c} text-white rounded-2xl flex items-center justify-center group-hover:rotate-6 transition-transform shadow-lg shadow-black/5`}>{d.i}</div>
                  <div>
                     <h3 className="text-3xl font-black mb-4 tracking-tighter uppercase leading-none">{d.t}</h3>
                     <p className="text-gray-400 font-medium text-sm leading-relaxed">{d.d}</p>
                  </div>
                  <button className="text-blue-600 font-black uppercase text-[10px] tracking-widest flex items-center gap-3 group-hover:gap-5 transition-all">Abrir Demostración <ArrowRight size={16}/></button>
               </motion.div>
             ))}
          </div>
          <div className="mt-20 p-12 bg-black text-white rounded-[50px] flex flex-col md:flex-row items-center justify-between gap-8">
             <div className="max-w-md"><h4 className="text-2xl font-black uppercase tracking-tight mb-2">¿No sabes qué elegir?</h4><p className="text-gray-500 text-xs font-medium">Nuestro equipo te asesorará para encontrar la arquitectura que mejor se adapte a tu meta de ventas.</p></div>
             <button onClick={()=>setPage('CONTACT')} className="bg-blue-600 px-10 py-5 rounded-full font-black uppercase text-[10px] tracking-[0.2em] shadow-xl shadow-blue-500/20">Solicitar Asesoría</button>
          </div>
        </div>
      );
    }
  };

  return (
    <div className="min-h-screen bg-white font-sans text-black selection:bg-blue-600 selection:text-white antialiased">
      <Navbar setPage={setPage} currentPage={page} />

      {activeCatalog !== 'MAIN' && page === 'CATALOG' && (
        <button 
          onClick={() => setActiveCatalog('MAIN')} 
          className="fixed top-24 left-10 z-[1100] bg-white p-4 rounded-full shadow-2xl border border-gray-100 hover:scale-110 active:scale-95 transition-all flex items-center justify-center"
        >
          <ChevronLeft size={24} />
        </button>
      )}

      <AnimatePresence mode="wait">
        <motion.div 
          key={page + activeCatalog} 
          initial={{ opacity: 0, x: 20 }} 
          animate={{ opacity: 1, x: 0 }} 
          exit={{ opacity: 0, x: -20 }}
          transition={{ duration: 0.5 }}
        >
          {page === 'HOME' && (
            <section className="min-h-screen pt-40 px-6 overflow-hidden bg-white">
              <div className="max-w-6xl mx-auto flex flex-col items-center text-center">
                <motion.div initial={{ opacity: 0 }} animate={{ opacity: 1 }} className="mb-10 px-6 py-2 bg-blue-50 text-blue-600 rounded-full text-[10px] font-black uppercase tracking-[0.5em] border border-blue-100">
                  Estudio de Ingeniería Estética
                </motion.div>
                <h1 className="text-6xl md:text-[110px] font-black tracking-tighter leading-[0.85] mb-12 uppercase">
                  Vende más, <br /> 
                  <span className="text-transparent bg-clip-text bg-gradient-to-r from-blue-600 to-indigo-400 italic">luce increíble.</span>
                </h1>
                <p className="text-xl md:text-2xl text-gray-400 font-medium max-w-2xl mb-16 leading-relaxed">
                  No vendemos "páginas web". Creamos activos digitales de alto rendimiento que posicionan tu negocio frente a toda la competencia local.
                </p>
                <div className="flex flex-col md:flex-row gap-6 mb-24">
                  <button onClick={() => setPage('CATALOG')} className="bg-black text-white px-12 py-5 rounded-3xl font-black text-[11px] uppercase tracking-[0.3em] flex items-center gap-5 hover:bg-blue-600 transition-all shadow-2xl shadow-blue-200">
                    Ver Catálogo <ArrowRight size={18} />
                  </button>
                  <button onClick={() => setPage('SIMULATIONS')} className="px-12 py-5 border-2 border-gray-100 rounded-3xl font-black text-[11px] uppercase tracking-[0.3em] hover:border-black transition-all flex items-center gap-3">
                    Branding IA ✨
                  </button>
                </div>
                <div className="grid grid-cols-2 md:grid-cols-4 gap-6 w-full pt-12 border-t">
                  {[{i:<Zap/>, t:"Carga Veloz"}, {i:<Smartphone/>, t:"Todo Móvil"}, {i:<Star/>, t:"Diseño Premium"}, {i:<CheckCircle2/>, t:"Garantía Nexus"}].map((f, i) => (
                    <div key={i} className="flex flex-col items-center gap-2"><div className="text-blue-600">{f.i}</div><span className="text-[9px] font-bold uppercase tracking-widest text-gray-400">{f.t}</span></div>
                  ))}
                </div>
              </div>
            </section>
          )}

          {page === 'CATALOG' && renderCatalogView()}
          {page === 'SIMULATIONS' && <SimulationsPage />}
          
          {page === 'PRICING' && (
            <div className="pt-32 pb-24 px-6 text-center max-w-5xl mx-auto">
               <SectionTitle title="Inversión en Crecimiento" subtitle="Transparencia Total" />
               <div className="grid grid-cols-1 md:grid-cols-3 gap-8">
                  {[
                    { n: "Básico", p: "8,900", d: "Presencia local sólida para atraer tus primeros clientes digitales.", l: ["Diseño 100% Móvil", "WhatsApp Directo", "Mapa Interactivo"] },
                    { n: "Profesional", p: "18,500", d: "La opción preferida para negocios que ya están escalando.", best: true, l: ["Hasta 5 Secciones", "Diseño IA Custom", "SEO Local Pro"] },
                    { n: "Élite", p: "35,000", d: "Estrategia digital absoluta con personalización de lujo.", l: ["E-commerce Completo", "Panel Admin Pro", "Soporte Prioritario"] }
                  ].map(plan => (
                    <div key={plan.n} className={`p-12 rounded-[50px] flex flex-col gap-6 text-left transition-all ${plan.best ? 'bg-black text-white shadow-2xl scale-105 relative overflow-hidden' : 'bg-gray-50 border border-gray-100'}`}>
                       {plan.best && <div className="absolute top-8 right-[-35px] bg-blue-600 text-white text-[8px] font-black uppercase py-1 px-10 rotate-45">Popular</div>}
                       <h4 className="text-[10px] font-black uppercase tracking-[0.3em] opacity-60">{plan.n}</h4>
                       <div className="text-5xl font-black tracking-tighter">${plan.p} <span className="text-xs font-normal opacity-40">MXN</span></div>
                       <p className="text-xs opacity-60 font-medium leading-relaxed">{plan.d}</p>
                       <div className="space-y-4 my-8">
                          {plan.l.map(li => <div key={li} className="flex gap-3 items-center text-[10px] font-bold uppercase tracking-tight"><CheckCircle2 size={14} className="text-blue-500"/> {li}</div>)}
                       </div>
                       <button className={`mt-auto py-5 rounded-3xl font-black uppercase text-[10px] tracking-widest transition-all ${plan.best ? 'bg-blue-600 text-white shadow-lg shadow-blue-500/30' : 'bg-black text-white hover:bg-gray-800'}`}>Empezar Ahora</button>
                    </div>
                  ))}
               </div>
            </div>
          )}

          {page === 'CONTACT' && (
             <div className="pt-40 pb-24 px-6 max-w-xl mx-auto text-center">
                <SectionTitle title="Convierte tu visión en éxito" subtitle="Punto de Contacto" />
                <div className="bg-gray-50 p-12 rounded-[60px] border border-gray-100 space-y-4 text-left shadow-inner">
                   <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
                      <input className="w-full p-6 rounded-3xl border-none shadow-sm bg-white outline-none font-medium text-sm" placeholder="Tu Nombre" />
                      <input className="w-full p-6 rounded-3xl border-none shadow-sm bg-white outline-none font-medium text-sm" placeholder="Tu Correo" />
                   </div>
                   <input className="w-full p-6 rounded-3xl border-none shadow-sm bg-white outline-none font-medium text-sm" placeholder="Nombre de tu Negocio" />
                   <textarea className="w-full p-6 rounded-3xl border-none shadow-sm bg-white h-48 outline-none font-medium text-sm resize-none" placeholder="¿Cuál es tu meta de ventas? (No necesitas términos técnicos, solo cuéntanos qué quieres lograr)" />
                   <button className="w-full py-6 bg-blue-600 text-white rounded-3xl font-black uppercase text-[10px] tracking-[0.4em] shadow-2xl shadow-blue-100 hover:scale-[1.02] transition-transform flex items-center justify-center gap-4">
                     Enviar Mensaje <Rocket size={18}/>
                   </button>
                </div>
                <div className="mt-12 flex justify-center gap-12 grayscale opacity-40">
                   <div className="flex flex-col items-center"><Award/><span className="text-[8px] font-bold mt-2 uppercase">Certificado UX</span></div>
                   <div className="flex flex-col items-center"><ShieldCheck/><span className="text-[8px] font-bold mt-2 uppercase">100% Seguro</span></div>
                </div>
             </div>
          )}
        </motion.div>
      </AnimatePresence>

      <footer className="py-24 px-6 border-t mt-20 bg-white">
        <div className="max-w-[1200px] mx-auto flex flex-col md:flex-row justify-between items-center gap-12">
          <div className="text-center md:text-left">
            <h3 className="text-3xl font-black tracking-tighter mb-4">NEXUS.</h3>
            <p className="text-[10px] text-gray-400 uppercase tracking-widest leading-loose">
              © 2026 Nexus Studio Digital.<br />
              Ingeniería Estética para el Crecimiento Comercial.
            </p>
          </div>
          <div className="flex gap-10 text-[10px] font-black uppercase tracking-[0.3em] text-gray-400">
             <span className="hover:text-blue-600 cursor-pointer flex items-center gap-2"><Instagram size={14}/> Instagram</span>
             <span className="hover:text-blue-600 cursor-pointer flex items-center gap-2"><Linkedin size={14}/> LinkedIn</span>
             <span className="hover:text-blue-600 cursor-pointer flex items-center gap-2"><Facebook size={14}/> Facebook</span>
          </div>
          <div className="flex items-center gap-3 text-[10px] font-black text-blue-600 bg-blue-50 px-6 py-3 rounded-full uppercase tracking-[0.2em] border border-blue-100">
            <Globe size={16} /> Global Studio
          </div>
        </div>
      </footer>
    </div>
  );
}

