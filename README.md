import { useState, useEffect, useRef } from "react";

// ─── PALETTE ────────────────────────────────────────────────
const C = {
  bg:       "#080810",
  surface:  "#0F0F1A",
  card:     "#13131F",
  cardHov:  "#181828",
  border:   "#252538",
  borderHi: "#3A3A60",
  red:      "#D92B3A",
  redDim:   "#8C1B26",
  redGlow:  "#D92B3A44",
  gold:     "#E8B84B",
  teal:     "#2DD4BF",
  text:     "#F0EFF8",
  muted:    "#7A79A0",
  dim:      "#3A3A60",
  success:  "#34D399",
  paypal:   "#009CDE",
};

// ─── MOCK DATA ───────────────────────────────────────────────
const INIT_MANGAS = [
  {
    id: 1, title: "Kage no Sekai", genre: "Acción / Fantasía", status: "En curso",
    cover: null, description: "Un joven descubre que puede manipular las sombras y debe elegir entre la luz y la oscuridad.",
    chapters: [
      { id: 1, number: 1, title: "El Despertar", pages: 24, date: "2025-01-10", views: 1240, images: [] },
      { id: 2, number: 2, title: "La Primera Batalla", pages: 20, date: "2025-01-24", views: 980, images: [] },
      { id: 3, number: 3, title: "El Ritual Oscuro", pages: 22, date: "2025-02-07", views: 860, images: [] },
    ],
  },
  {
    id: 2, title: "Hikari to Yami", genre: "Romance / Drama", status: "Completo",
    cover: null, description: "Dos almas opuestas se encuentran bajo la misma lluvia y descubren que el destino siempre tiene un plan.",
    chapters: [
      { id: 4, number: 1, title: "Lluvia de Abril", pages: 18, date: "2025-02-05", views: 720, images: [] },
      { id: 5, number: 2, title: "El Primer Encuentro", pages: 21, date: "2025-02-19", views: 610, images: [] },
    ],
  },
];

const INIT_COMMENTS = [
  { id: 1, mangaId: 1, chapterId: 1, user: "Lector_MX", text: "¡Increíble traducción! Se nota el esfuerzo.", date: "2025-01-11", likes: 14 },
  { id: 2, mangaId: 1, chapterId: 2, user: "ShadowFan99", text: "El capítulo 2 estuvo brutal, gracias Alexander!", date: "2025-01-25", likes: 9 },
  { id: 3, mangaId: 2, chapterId: 4, user: "RomanceReader", text: "Por favor sigan traduciendo esta serie 😭❤️", date: "2025-02-06", likes: 21 },
  { id: 4, mangaId: 1, chapterId: 3, user: "MangaOtaku_", text: "La calidad de traducción es top, que no pare!", date: "2025-02-08", likes: 7 },
];

const INIT_SOCIALS = {
  twitter: "", instagram: "", facebook: "", youtube: "", tiktok: "",
  discord: "", paypal: "",
};

const RETENTION = [
  { week: "Sem 1", visits: 320 }, { week: "Sem 2", visits: 480 },
  { week: "Sem 3", visits: 720 }, { week: "Sem 4", visits: 650 },
  { week: "Sem 5", visits: 910 }, { week: "Sem 6", visits: 1050 },
  { week: "Sem 7", visits: 980 }, { week: "Sem 8", visits: 1240 },
];

const GENRES = ["Acción","Aventura","Comedia","Drama","Fantasía","Horror","Romance","Sci-Fi","Shounen","Shoujo","Seinen","Josei","Isekai","Misterio"];
const STATUSES = ["En curso","Completo","En pausa","Cancelado"];

let _uid = 200;
const uid = () => ++_uid;

const statusColor = (s) =>
  s==="En curso" ? C.success : s==="Completo" ? C.gold : s==="En pausa" ? C.teal : C.muted;

// ─── STYLES ──────────────────────────────────────────────────
const S = {
  app: { minHeight:"100vh", background:C.bg, color:C.text, fontFamily:"'Segoe UI',system-ui,sans-serif", display:"flex", flexDirection:"column" },
  nav: { background:`${C.surface}EE`, backdropFilter:"blur(12px)", borderBottom:`1px solid ${C.border}`, padding:"0 24px", display:"flex", alignItems:"center", gap:8, height:58, position:"sticky", top:0, zIndex:200 },
  logo: { display:"flex", alignItems:"center", gap:10, cursor:"pointer", textDecoration:"none" },
  logoText: { fontWeight:900, fontSize:21, letterSpacing:-0.5, color:C.text },
  logoAccent: { color:C.red },
  navBtn: (a) => ({ background:a?`${C.red}18`:"transparent", border:a?`1px solid ${C.red}44`:`1px solid transparent`, color:a?C.red:C.muted, borderRadius:8, padding:"6px 14px", cursor:"pointer", fontSize:13, fontWeight:700, transition:"all .15s" }),
  page: { flex:1, padding:"28px 20px", maxWidth:1120, margin:"0 auto", width:"100%", boxSizing:"border-box" },
  h1: { fontSize:22, fontWeight:900, marginBottom:20, paddingLeft:12, borderLeft:`4px solid ${C.red}`, color:C.text },
  grid: { display:"grid", gridTemplateColumns:"repeat(auto-fill,minmax(185px,1fr))", gap:18 },
  card: { background:C.card, border:`1px solid ${C.border}`, borderRadius:14, overflow:"hidden", cursor:"pointer", transition:"transform .2s,box-shadow .2s,border-color .2s" },
  cover: { height:230, background:`linear-gradient(140deg,#1A0A1A,#0A0A20)`, display:"flex", alignItems:"center", justifyContent:"center", fontSize:56, position:"relative", overflow:"hidden" },
  coverStripe: { position:"absolute", top:0, left:0, right:0, height:3, background:`linear-gradient(90deg,${C.red},${C.redDim})` },
  cardBody: { padding:"12px 14px 16px" },
  badge: (color) => ({ display:"inline-flex", alignItems:"center", gap:4, background:`${color}1A`, color, border:`1px solid ${color}33`, borderRadius:20, fontSize:11, fontWeight:700, padding:"2px 9px" }),
  btn: (v="primary",sz="md") => ({
    background: v==="primary"?`linear-gradient(135deg,${C.red},${C.redDim})`:v==="teal"?`linear-gradient(135deg,${C.teal},#1A9E90)`:v==="danger"?`${C.red}22`:"transparent",
    color: v==="danger"?C.red:v==="ghost"?C.muted:C.text,
    border: v==="ghost"?`1px solid ${C.border}`:v==="danger"?`1px solid ${C.red}44`:"none",
    borderRadius:8, padding:sz==="sm"?"5px 12px":"8px 18px",
    cursor:"pointer", fontSize:sz==="sm"?12:14, fontWeight:700, transition:"opacity .2s, filter .2s", display:"inline-flex", alignItems:"center", gap:6,
  }),
  input: { background:C.surface, border:`1px solid ${C.border}`, borderRadius:8, color:C.text, padding:"9px 14px", fontSize:14, width:"100%", boxSizing:"border-box", outline:"none", transition:"border-color .15s" },
  select: { background:C.surface, border:`1px solid ${C.border}`, borderRadius:8, color:C.text, padding:"9px 14px", fontSize:14, width:"100%", boxSizing:"border-box" },
  label: { fontSize:11, fontWeight:800, color:C.muted, marginBottom:5, display:"block", textTransform:"uppercase", letterSpacing:.7 },
  modal: { position:"fixed", inset:0, background:"#000000CC", zIndex:500, display:"flex", alignItems:"center", justifyContent:"center", padding:16 },
  modalBox: { background:C.card, border:`1px solid ${C.borderHi}`, borderRadius:18, padding:26, width:"100%", maxWidth:540, maxHeight:"92vh", overflowY:"auto" },
  row: { display:"flex", alignItems:"center", gap:12, background:C.surface, borderRadius:10, padding:"10px 14px", border:`1px solid ${C.border}`, marginBottom:8 },
  statCard: { background:C.card, border:`1px solid ${C.border}`, borderRadius:14, padding:20 },
  adminTab: (a) => ({ background:a?`${C.red}18`:"transparent", border:`1px solid ${a?C.red:C.border}`, color:a?C.red:C.muted, borderRadius:8, padding:"7px 16px", cursor:"pointer", fontSize:13, fontWeight:700, transition:"all .15s" }),
};

// ═════════════════════════════════════════════════════════════
export default function App() {
  const [tab, setTab] = useState("home");
  const [mangas, setMangas] = useState(INIT_MANGAS);
  const [comments, setComments] = useState(INIT_COMMENTS);
  const [socials, setSocials] = useState(INIT_SOCIALS);
  const [reading, setReading] = useState(null);
  const [modal, setModal] = useState(null);
  const [selected, setSelected] = useState(null);
  const [form, setForm] = useState({});
  const [adminTab, setAdminTab] = useState("mangas");
  const [toast, setToast] = useState(null);

  const showToast = (msg, color=C.success) => {
    setToast({ msg, color });
    setTimeout(() => setToast(null), 2800);
  };

  const closeModal = () => { setModal(null); setSelected(null); setForm({}); };

  // manga CRUD
  const saveManga = () => {
    if (!form.title?.trim()) return;
    setMangas(ms => [...ms, { ...form, id:uid(), chapters:[], cover:null }]);
    closeModal(); showToast("Manga agregado ✓");
  };
  const updateManga = () => {
    setMangas(ms => ms.map(m => m.id===selected.id ? {...m,...form} : m));
    closeModal(); showToast("Manga actualizado ✓");
  };
  const deleteManga = (id) => { setMangas(ms => ms.filter(m => m.id!==id)); showToast("Manga eliminado","#E63B3B"); };

  // chapter CRUD
  const saveChapter = () => {
    if (!form.title?.trim()) return;
    const ch = { id:uid(), number:Number(form.number), title:form.title, pages:0, date:new Date().toISOString().slice(0,10), views:0, images:[] };
    setMangas(ms => ms.map(m => m.id===selected.id ? {...m, chapters:[...m.chapters, ch].sort((a,b)=>a.number-b.number)} : m));
    closeModal(); showToast("Capítulo agregado ✓");
  };
  const deleteChapter = (mangaId, chId) => {
    setMangas(ms => ms.map(m => m.id===mangaId ? {...m, chapters:m.chapters.filter(c=>c.id!==chId)} : m));
  };

  const saveSocials = () => { showToast("Redes sociales guardadas ✓"); };

  if (reading) return (
    <Reader reading={reading} mangas={mangas} comments={comments}
      onAddComment={(c)=>setComments(cs=>[...cs,c])}
      onClose={()=>setReading(null)}
      onChapter={(m,ch)=>setReading({manga:m,chapter:ch})}/>
  );

  return (
    <div style={S.app}>
      {/* TOAST */}
      {toast && (
        <div style={{position:"fixed",bottom:24,right:24,zIndex:999,background:toast.color,color:"#fff",borderRadius:10,padding:"10px 20px",fontWeight:700,fontSize:14,boxShadow:"0 4px 24px #0006"}}>
          {toast.msg}
        </div>
      )}

      {/* NAV */}
      <nav style={S.nav}>
        <div style={S.logo} onClick={()=>setTab("home")}>
          <span style={{fontSize:22}}>⚔️</span>
          <span style={S.logoText}>Alexander<span style={S.logoAccent}>Scan</span></span>
        </div>
        <div style={{flex:1}}/>
        <button style={S.navBtn(tab==="home")} onClick={()=>setTab("home")}>Inicio</button>
        <button style={S.navBtn(tab==="library")} onClick={()=>setTab("library")}>Biblioteca</button>
        {socials.paypal && (
          <a href={`https://paypal.me/${socials.paypal}`} target="_blank" rel="noreferrer"
            style={{...S.btn("teal","sm"), textDecoration:"none", fontSize:12}}>
            💙 Apoyar
          </a>
        )}
        <button style={{...S.navBtn(tab==="admin"), marginLeft:8}} onClick={()=>setTab("admin")}>⚙ Admin</button>
      </nav>

      {/* HOME */}
      {tab==="home" && <HomePage mangas={mangas} socials={socials} onRead={(m,ch)=>setReading({manga:m,chapter:ch})} onLibrary={()=>setTab("library")}/>}

      {/* LIBRARY */}
      {tab==="library" && (
        <div style={S.page}>
          <p style={S.h1}>Biblioteca Completa</p>
          <div style={S.grid}>
            {mangas.map(m => (
              <MangaCard key={m.id} manga={m} onClick={()=>{ setSelected(m); setModal("view"); }}/>
            ))}
          </div>
        </div>
      )}

      {/* ADMIN */}
      {tab==="admin" && (
        <div style={S.page}>
          <p style={S.h1}>Panel AlexanderScan</p>
          <div style={{display:"flex",gap:8,marginBottom:24,flexWrap:"wrap"}}>
            {[["mangas","📚 Mangas"],["comments","💬 Comentarios"],["stats","📊 Estadísticas"],["socials","🌐 Redes & PayPal"]].map(([k,l])=>(
              <button key={k} style={S.adminTab(adminTab===k)} onClick={()=>setAdminTab(k)}>{l}</button>
            ))}
          </div>

          {/* MANGAS PANEL */}
          {adminTab==="mangas" && (
            <>
              <div style={{display:"flex",justifyContent:"flex-end",marginBottom:16}}>
                <button style={S.btn()} onClick={()=>{setForm({title:"",genre:GENRES[0],status:STATUSES[0],description:""});setModal("addManga");}}>+ Nuevo Manga</button>
              </div>
              {mangas.map(m => (
                <div key={m.id} style={{...S.statCard,marginBottom:14}}>
                  <div style={{display:"flex",alignItems:"center",gap:14,flexWrap:"wrap"}}>
                    <div style={{width:44,height:60,borderRadius:8,background:`linear-gradient(135deg,${C.redDim},#1A0A1A)`,display:"flex",alignItems:"center",justifyContent:"center",fontSize:22,flexShrink:0}}>📗</div>
                    <div style={{flex:1,minWidth:120}}>
                      <div style={{fontWeight:800,fontSize:16}}>{m.title}</div>
                      <div style={{fontSize:12,color:C.muted,marginTop:2}}>{m.genre} · <span style={{color:statusColor(m.status)}}>{m.status}</span></div>
                      <div style={{fontSize:12,color:C.muted}}>{m.chapters.length} caps · {m.chapters.reduce((a,c)=>a+c.views,0).toLocaleString()} vistas</div>
                    </div>
                    <div style={{display:"flex",gap:8,flexWrap:"wrap"}}>
                      <button style={S.btn("ghost","sm")} onClick={()=>{setSelected(m);setForm({title:"",number:m.chapters.length+1});setModal("addChapter");}}>+ Cap</button>
                      <button style={S.btn("ghost","sm")} onClick={()=>{setSelected(m);setForm({...m});setModal("editManga");}}>✏️ Editar</button>
                      <button style={S.btn("danger","sm")} onClick={()=>deleteManga(m.id)}>🗑</button>
                    </div>
                  </div>
                  {m.chapters.length>0 && (
                    <div style={{marginTop:12}}>
                      {m.chapters.map(ch=>(
                        <div key={ch.id} style={S.row}>
                          <span style={S.badge(C.red)}>#{ch.number}</span>
                          <span style={{flex:1,fontSize:13,fontWeight:600}}>{ch.title}</span>
                          <span style={{fontSize:12,color:C.muted}}>{ch.date}</span>
                          <span style={{fontSize:12,color:C.gold}}>👁 {ch.views}</span>
                          <button style={{background:"transparent",border:"none",color:C.red,cursor:"pointer",fontSize:15}} onClick={()=>deleteChapter(m.id,ch.id)}>✕</button>
                        </div>
                      ))}
                    </div>
                  )}
                </div>
              ))}
            </>
          )}

          {/* COMMENTS PANEL */}
          {adminTab==="comments" && (
            <CommentsPanel comments={comments} mangas={mangas} onDelete={(id)=>{setComments(cs=>cs.filter(c=>c.id!==id));showToast("Comentario eliminado","#E63B3B");}}/>
          )}

          {/* STATS PANEL */}
          {adminTab==="stats" && <StatsPanel mangas={mangas} comments={comments}/>}

          {/* SOCIALS PANEL */}
          {adminTab==="socials" && (
            <SocialsPanel socials={socials} setSocials={setSocials} onSave={saveSocials}/>
          )}
        </div>
      )}

      {/* MODALS */}
      {modal==="addManga" && <Modal title="Nuevo Manga" onClose={closeModal}><MangaForm form={form} setForm={setForm}/><ModalActions onSave={saveManga} onCancel={closeModal} label="Guardar Manga"/></Modal>}
      {modal==="editManga" && <Modal title={`Editar: ${selected?.title}`} onClose={closeModal}><MangaForm form={form} setForm={setForm}/><ModalActions onSave={updateManga} onCancel={closeModal} label="Actualizar"/></Modal>}
      {modal==="addChapter" && (
        <Modal title={`Nuevo Capítulo — ${selected?.title}`} onClose={closeModal}>
          <div style={{display:"flex",flexDirection:"column",gap:14}}>
            <Field label="Número"><input type="number" style={S.input} value={form.number||""} onChange={e=>setForm(f=>({...f,number:e.target.value}))}/></Field>
            <Field label="Título"><input style={S.input} value={form.title||""} placeholder="Nombre del capítulo" onChange={e=>setForm(f=>({...f,title:e.target.value}))}/></Field>
            <Field label="Páginas (imágenes)">
              <div style={{background:C.surface,border:`2px dashed ${C.border}`,borderRadius:10,padding:24,textAlign:"center",color:C.muted}}>
                🖼️ Arrastra imágenes aquí<br/><span style={{fontSize:11}}>(Sube JPG/PNG de las páginas)</span>
              </div>
            </Field>
          </div>
          <ModalActions onSave={saveChapter} onCancel={closeModal} label="Guardar Capítulo"/>
        </Modal>
      )}
      {modal==="view" && selected && (
        <Modal title={selected.title} onClose={closeModal}>
          <div style={{fontSize:13,color:C.muted,marginBottom:10}}>{selected.genre} · <span style={{color:statusColor(selected.status)}}>{selected.status}</span></div>
          <p style={{fontSize:14,lineHeight:1.65,marginBottom:16,color:`${C.text}CC`}}>{selected.description}</p>
          <div style={{fontSize:11,color:C.muted,fontWeight:800,textTransform:"uppercase",letterSpacing:.7,marginBottom:10}}>Capítulos</div>
          {selected.chapters.length===0 && <p style={{color:C.muted,fontSize:13}}>Sin capítulos disponibles.</p>}
          {selected.chapters.map(ch=>(
            <div key={ch.id} style={{...S.row,cursor:"pointer"}} onClick={()=>{closeModal();setReading({manga:selected,chapter:ch});}}>
              <span style={S.badge(C.red)}>#{ch.number}</span>
              <span style={{flex:1,fontSize:13,fontWeight:700}}>{ch.title}</span>
              <span style={{fontSize:11,color:C.muted}}>{ch.date}</span>
              <span style={{color:C.red,fontSize:13}}>▶ Leer</span>
            </div>
          ))}
        </Modal>
      )}
    </div>
  );
}

// ─── HOME PAGE ───────────────────────────────────────────────
function HomePage({ mangas, socials, onRead, onLibrary }) {
  const latest = [...mangas].flatMap(m=>m.chapters.map(c=>({...c,manga:m}))).sort((a,b)=>new Date(b.date)-new Date(a.date)).slice(0,6);
  return (
    <div>
      {/* HERO */}
      <div style={{background:`linear-gradient(160deg,#120010 0%,${C.bg} 60%)`,borderBottom:`1px solid ${C.border}`,padding:"56px 24px 48px",textAlign:"center",position:"relative",overflow:"hidden"}}>
        <div style={{position:"absolute",top:0,left:0,right:0,height:3,background:`linear-gradient(90deg,transparent,${C.red},transparent)`}}/>
        <div style={{maxWidth:640,margin:"0 auto"}}>
          <div style={{fontSize:13,letterSpacing:3,color:C.red,fontWeight:800,textTransform:"uppercase",marginBottom:12}}>by Alexanderscan01</div>
          <h1 style={{fontSize:"clamp(32px,6vw,60px)",fontWeight:900,margin:"0 0 16px",lineHeight:1.1,letterSpacing:-2}}>
            Alexander<span style={{color:C.red}}>Scan</span>
          </h1>
          <p style={{fontSize:16,color:C.muted,marginBottom:28,lineHeight:1.6}}>Manga traducido con pasión — directo al español para toda la comunidad.</p>
          <div style={{display:"flex",gap:12,justifyContent:"center",flexWrap:"wrap"}}>
            <button style={S.btn()} onClick={onLibrary}>📚 Ver Biblioteca</button>
            {socials.paypal && (
              <a href={`https://paypal.me/${socials.paypal}`} target="_blank" rel="noreferrer" style={{...S.btn("teal"),textDecoration:"none"}}>💙 Apoyar al proyecto</a>
            )}
          </div>
          {/* Social icons */}
          <SocialBar socials={socials}/>
        </div>
      </div>

      {/* LATEST CHAPTERS */}
      <div style={{...{padding:"32px 24px"},maxWidth:1120,margin:"0 auto"}}>
        <p style={{fontSize:18,fontWeight:900,marginBottom:18,paddingLeft:12,borderLeft:`4px solid ${C.red}`}}>Últimos Capítulos</p>
        <div style={{display:"grid",gridTemplateColumns:"repeat(auto-fill,minmax(240px,1fr))",gap:14}}>
          {latest.map(ch=>(
            <div key={ch.id} style={{...S.card,display:"flex",gap:12,padding:14,cursor:"pointer"}}
              onMouseEnter={e=>{e.currentTarget.style.borderColor=C.red;e.currentTarget.style.background=C.cardHov;}}
              onMouseLeave={e=>{e.currentTarget.style.borderColor=C.border;e.currentTarget.style.background=C.card;}}
              onClick={()=>onRead(ch.manga,ch)}
            >
              <div style={{width:48,height:64,borderRadius:8,background:`linear-gradient(135deg,${C.redDim}44,#0A0A1A)`,display:"flex",alignItems:"center",justifyContent:"center",fontSize:22,flexShrink:0}}>📖</div>
              <div style={{flex:1,minWidth:0}}>
                <div style={{fontSize:11,color:C.red,fontWeight:8
