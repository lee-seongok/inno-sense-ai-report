import React, { useState, useEffect, useRef } from 'react';
import { 
  Plus, Trash2, Wand2, Settings, Save, CheckCircle, 
  Beaker, Calendar, Image as ImageIcon, MessageSquare, ShieldCheck,
  X, FolderOpen, ClipboardList, HardDrive, ClipboardCheck, 
  Sparkles, ArrowRightLeft, AlertCircle, Loader2, ArrowLeft, ArrowRight, Printer
} from 'lucide-react';

/**
 * 🛡️ ANTI-LOOP STYLE CONFIGURATION
 * 모든 디자인 토큰을 클래스로 통합 관리하여 본문 코드를 경량화하고 무한 루프를 방지합니다.
 */
const CLASSES = {
  card: "bg-white rounded-[1.5rem] shadow-xl border border-slate-200 p-8 relative overflow-hidden",
  input: "w-full bg-[#f8fafc] border border-slate-200 rounded-xl px-5 py-3.5 focus:ring-2 focus:ring-blue-500 outline-none font-bold text-slate-700 shadow-sm transition-all",
  label: "text-[11px] font-bold text-slate-400 ml-1 uppercase tracking-tight mb-2 block",
  btnBlue: "flex items-center gap-2 bg-[#2d62ed] hover:bg-blue-700 text-white px-5 py-2.5 rounded-xl text-xs font-black transition-all shadow-md active:scale-95 disabled:opacity-50",
  btnGhost: "flex items-center gap-2 bg-slate-50 hover:bg-slate-100 text-slate-500 px-4 py-2 rounded-xl text-xs font-bold border border-slate-200 transition-all",
  tableTh: "px-6 py-4 text-left border border-slate-200 text-slate-500 font-black uppercase text-[10px] tracking-wider bg-slate-50",
  tableTd: "p-3 border border-slate-200 text-sm font-medium text-slate-600",
  printTitleBar: "text-[12px] font-bold bg-black text-white inline-block px-6 py-1.5 rounded-r-full mb-5 uppercase tracking-widest leading-none",
  edgeText: "text-[8.5px] text-[#94a3b8] font-normal absolute font-sans whitespace-nowrap z-0",
  modalBackdrop: "fixed inset-0 z-[10000] bg-black/70 backdrop-blur-md p-4 flex items-center justify-center overflow-hidden"
};

const CATEGORIES = ['작업준비', 'Loop구성', '세정제 충전', '순환세정', '역방향 세정', 'Drain', 'Rinse', '폐수 회수', '기타'];
const PHOTO_TAGS = [
  { label: '전', value: 'Before', color: 'bg-red-500' },
  { label: '중', value: 'Process', color: 'bg-amber-500' },
  { label: '후', value: 'Final', color: 'bg-emerald-500' },
  { label: '기타', value: 'Other', color: 'bg-slate-500' }
];

// --- 유틸리티 ---
const encodeKey = (str) => str ? btoa(encodeURIComponent(str.trim())) : null;
const decodeKey = (str) => {
  if (!str) return null;
  try { return decodeURIComponent(atob(str)); } catch(e) { return null; }
};

const optimizeImg = (file, maxW = 1000) => {
  return new Promise((resolve) => {
    const reader = new FileReader();
    reader.readAsDataURL(file);
    reader.onload = (e) => {
      const img = new Image();
      img.src = e.target.result;
      img.onload = () => {
        const canvas = document.createElement('canvas');
        let w = img.width, h = img.height;
        if (w > maxW) { h *= maxW / w; w = maxW; }
        canvas.width = w; canvas.height = h;
        const ctx = canvas.getContext('2d');
        ctx.clearRect(0, 0, w, h); 
        ctx.drawImage(img, 0, 0, w, h);
        resolve(canvas.toDataURL('image/png', 0.9));
      };
    };
  });
};

/** 🤖 AI 엔진: 3단계 자동 복구 호출 */
const generateAIContent = async (activeKey, body) => {
  const endpoints = [
    `https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash:generateContent?key=${activeKey}`,
    `https://generativelanguage.googleapis.com/v1/models/gemini-1.5-flash:generateContent?key=${activeKey}`
  ];
  for (const url of endpoints) {
    try {
      const res = await fetch(url, { method: 'POST', body: JSON.stringify(body), headers: { 'Content-Type': 'application/json' } });
      const json = await res.json();
      if (!json.error) return json;
    } catch (e) {}
  }
  throw new Error("AI 호출 실패");
};

// --- 공통 컴포넌트 ---
const FormField = ({ label, children, className = "" }) => (
  <div className={`space-y-1 ${className}`}>
    <label className={CLASSES.label}>{label}</label>
    {children}
  </div>
);

const SectionContainer = ({ title, icon, action, children, loading }) => (
  <section className={CLASSES.card}>
    <div className="flex items-center justify-between mb-8 pb-4 border-b border-slate-100">
      <div className="flex items-center gap-2 font-black">
        <span className="p-1.5 bg-blue-50 rounded-lg text-blue-600">{icon}</span>
        <h2 className="text-lg text-slate-800 tracking-tight">{title}</h2>
      </div>
      {action}
    </div>
    <div className="relative">
      {children}
      {loading && (
        <div className="absolute inset-0 bg-white/70 backdrop-blur-[2px] z-10 flex flex-col items-center justify-center gap-3 rounded-2xl animate-in fade-in">
          <Loader2 className="animate-spin text-blue-600" size={32} />
          <p className="text-blue-600 text-xs font-black uppercase tracking-widest">AI 분석 중...</p>
        </div>
      )}
    </div>
  </section>
);

// --- 메인 앱 ---
export default function App() {
  const [viewMode, setViewMode] = useState('input');
  const [loading, setLoading] = useState({ overview: false, photos: false, final: false });
  const [toast, setToast] = useState(null);
  const [modals, setModals] = useState({ settings: false, saveAs: false, editor: false, aiReview: false });
  const [editImgIdx, setEditImgIdx] = useState(null);
  const [fileName, setFileName] = useState('');
  const fileRef = useRef(null);

  const [formData, setFormData] = useState({
    docNo: '', date: new Date().toISOString().split('T')[0],
    client: '', clientContact: '', project: '', equipmentName: '', equipmentSpec: '',
    overview: '', chemicals: [{ id: 1, name: '', amount: '', desc: '' }],
    schedule: [{ id: 1, date: '', time: '', category: '작업준비', content: '' }],
    photos: [], finalConclusion: ''
  });

  const [settings, setSettings] = useState({
    companyName: '(주)이노센스', companyAddress: '창원시 성산구 동산로 220번길 23-1 법광빌딩 401호',
    companyPhone: '055-810-8080', companyFax: '055-810-8181', companyLogo: null,
    geminiKey: '', ceoName: '이성옥', ceoTitle: '대표이사', ceoStamp: null,
    managerName: '', managerTitle: '현장소장', managerStamp: null, footerTarget: 'CEO',
    reportTitle: 'Work Completion Report',
    headerLeft: new Date().toLocaleString('ko-KR'),
    headerRight: 'Inno Sense Pro v1.2.5',
    footerUrl: 'file:///G:/내 드라이브/Chemical/홈페이지/Work Report/workreport.html',
    footerInfo1: '창원시 성산구 동산로 220번길 23-1 법광빌딩 401호',
    footerInfo2: 'TEL: 055-810-8080 | FAX: 055-810-8181'
  });

  const [aiResult, setAiResult] = useState({ original: '', suggested: '', field: '' });

  useEffect(() => {
    const savedKey = localStorage.getItem('inno_pro_key_v130_enc');
    if (savedKey) {
      const key = decodeKey(savedKey);
      if (key) setSettings(p => ({ ...p, geminiKey: key }));
    }
  }, []);

  useEffect(() => {
    const d = new Date(formData.date);
    const yy = d.getFullYear().toString().substring(2);
    const mm = (d.getMonth() + 1).toString().padStart(2, '0');
    const dd = d.getDate().toString().padStart(2, '0');
    setFormData(prev => ({ ...prev, docNo: `Inno 제${yy}-${mm}${dd}01호` }));
    setFileName(`Inno_Report_${yy}${mm}${dd}`);
  }, [formData.date]);

  const notify = (text, type = 'success') => {
    setToast({ text, type });
    setTimeout(() => setToast(null), 3500);
  };

  const handleSaveAs = async () => {
    const blob = new Blob([JSON.stringify(formData, null, 2)], { type: 'application/json' });
    let success = false;
    if ('showSaveFilePicker' in window) {
      try {
        const handle = await window.showSaveFilePicker({
          suggestedName: `${fileName}.json`,
          types: [{ description: 'Project Data', accept: { 'application/json': ['.json'] } }]
        });
        const writable = await handle.createWritable();
        await writable.write(blob);
        await writable.close();
        success = true;
        notify("저장 성공");
      } catch (e) { if (e.name !== 'AbortError') notify("저장 오류", "error"); }
    }
    if (!success) {
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url; a.download = `${fileName}.json`;
      document.body.appendChild(a); a.click(); document.body.removeChild(a);
      URL.revokeObjectURL(url);
      notify("브라우저를 통해 다운로드되었습니다.", "info");
    }
    setModals(p => ({ ...p, saveAs: false }));
  };

  const runAI = async (type) => {
    if (!settings.geminiKey) { notify("API Key를 등록하세요.", "error"); setModals(p=>({...p, settings: true})); return; }
    const key = type === 'batch-photos' ? 'photos' : (type === 'overview' ? 'overview' : 'final');
    setLoading(p => ({ ...p, [key]: true }));

    try {
      let prompt = "";
      if (type === 'overview') {
        prompt = `설비: ${formData.equipmentName}\n초안: ${formData.overview}\n전문 사업 개요로 변환하십시오. 마arkdown은 쓰지 마세요.`;
        const res = await generateAIContent(settings.geminiKey, { contents: [{ parts: [{ text: prompt }] }] });
        setAiResult({ original: formData.overview, suggested: res.candidates[0].content.parts[0].text.trim(), field: 'overview' });
        setModals(p => ({ ...p, aiReview: true }));
      } else if (type === 'batch-photos') {
        prompt = `사진 설명 최적화 JSON 배열 출력: ["문구1", "문구2"]\n입력:\n${formData.photos.map(p=>p.description).join('\n')}`;
        const res = await generateAIContent(settings.geminiKey, { contents: [{ parts: [{ text: prompt }] }] });
        const parsed = JSON.parse(res.candidates[0].content.parts[0].text.replace(/```json/g, '').replace(/```/g, '').trim());
        setFormData(p => ({ ...p, photos: p.photos.map((item, i) => ({ ...item, description: parsed[i] || item.description })) }));
        notify("최적화 완료");
      } else if (type === 'final') {
        prompt = `기록:\n${formData.photos.map(p=>p.description).join('\n')}\n종합 결론을 700자 이내 공학적으로 작성하십시오.`;
        const res = await generateAIContent(settings.geminiKey, { contents: [{ parts: [{ text: prompt }] }] });
        setAiResult({ original: formData.finalConclusion, suggested: res.candidates[0].content.parts[0].text.trim(), field: 'finalConclusion' });
        setModals(p => ({ ...p, aiReview: true }));
      }
    } catch (e) { notify(`AI 오류: ${e.message}`, "error"); }
    finally { setLoading(p => ({ ...p, [key]: false })); }
  };

  const addPhotos = async (e) => {
    const files = Array.from(e.target.files || []); if(!files.length) return;
    setLoading(p => ({ ...p, photos: true }));
    const results = await Promise.all(files.map(async f => ({
      id: Math.random().toString(36).substr(2, 9),
      url: await optimizeImg(f),
      category: 'Before', description: '',
      settings: { rotate: 0, zoom: 1, x: 0, y: 0, brightness: 100 }
    })));
    setFormData(p => ({ ...p, photos: [...p.photos, ...results] }));
    setLoading(p => ({ ...p, photos: false }));
    e.target.value = '';
  };

  return (
    <div className="min-h-screen bg-[#f1f5f9] font-bold text-slate-800">
      {toast && (
        <div className={`fixed bottom-10 left-1/2 -translate-x-1/2 z-[11000] flex items-center gap-3 px-8 py-4 rounded-2xl shadow-2xl animate-in fade-in duration-300 ${toast.type === 'success' ? 'bg-[#2d62ed] text-white' : 'bg-red-600 text-white'}`}>
          {toast.type === 'success' ? <CheckCircle size={20} /> : <AlertCircle size={20} />}
          <span>{toast.text}</span>
        </div>
      )}

      {/* 헤더 */}
      <header className="bg-white/80 backdrop-blur-md px-8 py-3 flex items-center justify-between border-b sticky top-0 z-[500] no-print">
        <div className="flex items-center gap-2">
          <div className="bg-[#2d62ed] p-1.5 rounded-lg shadow-md"><ShieldCheck className="text-white" /></div>
          <div><h1 className="text-lg italic leading-none font-sans font-black">INNO SENSE</h1><p className="text-[9px] text-[#2d62ed] uppercase font-black">Precision Report AI</p></div>
        </div>
        <div className="flex bg-slate-100 p-1 rounded-full border shadow-inner">
          <button onClick={() => setViewMode('input')} className={`px-8 py-2 rounded-full text-xs font-black transition-all ${viewMode === 'input' ? "bg-white shadow-sm text-[#2d62ed]" : "text-slate-400"}`}>INPUT</button>
          <button onClick={() => setViewMode('preview')} className={`px-8 py-2 rounded-full text-xs font-black transition-all ${viewMode === 'preview' ? "bg-white shadow-sm text-[#2d62ed]" : "text-slate-400"}`}>PREVIEW</button>
        </div>
        <div className="flex items-center gap-3">
          <button onClick={() => fileRef.current.click()} className={CLASSES.btnGhost}><FolderOpen size={16}/> 열기<input type="file" ref={fileRef} className="hidden" accept=".json" onChange={e => {
            const f = e.target.files[0]; if (!f) return;
            const r = new FileReader(); r.onload = (ev) => { try { setFormData(JSON.parse(ev.target.result)); notify("로드 성공"); } catch(err) { notify("오류"); } };
            r.readAsText(f);
          }} /></button>
          <button onClick={() => setModals(p=>({...p, saveAs: true}))} className={CLASSES.btnBlue}><Save size={16}/> 저장 경로 지정</button>
          <button onClick={() => setModals(p=>({...p, settings: true}))} className="p-2.5 text-slate-400 hover:bg-slate-100 rounded-xl transition-all"><Settings size={20}/></button>
        </div>
      </header>

      <main className="max-w-[1400px] mx-auto mt-8 px-10 no-print animate-fade-in font-sans">
        {viewMode === 'input' ? (
          <div className="space-y-10">
            <SectionContainer title="기본 공사 정보" icon={<ClipboardList size={18}/>}>
              <div className="grid grid-cols-4 gap-6">
                <FormField label="보고서 작성일"><input type="date" value={formData.date} onChange={e => setFormData(p=>({...p, date: e.target.value}))} className={CLASSES.input}/></FormField>
                <FormField label="문서번호"><div className="bg-blue-50 border border-blue-100 rounded-xl px-5 py-3.5 text-blue-600 font-mono text-center shadow-inner uppercase">{formData.docNo}</div></FormField>
                <FormField label="고객사"><input value={formData.client} onChange={e => setFormData(p=>({...p, client: e.target.value}))} className={CLASSES.input}/></FormField>
                <FormField label="담당자"><input value={formData.clientContact} onChange={e => setFormData(p=>({...p, clientContact: e.target.value}))} className={CLASSES.input}/></FormField>
                <FormField label="공사명" className="col-span-3"><input value={formData.project} onChange={e => setFormData(p=>({...p, project: e.target.value}))} className={CLASSES.input}/></FormField>
                <FormField label="설비명"><input value={formData.equipmentName} onChange={e => setFormData(p=>({...p, equipmentName: e.target.value}))} className={CLASSES.input}/></FormField>
                <FormField label="설비 규격" className="col-span-4"><textarea rows={2} value={formData.equipmentSpec} onChange={e => setFormData(p=>({...p, equipmentSpec: e.target.value}))} className={`${CLASSES.input} resize-none`}/></FormField>
              </div>
            </SectionContainer>

            <SectionContainer title="공사 일정표" icon={<Calendar size={18}/>} action={<button onClick={() => setFormData(p => ({ ...p, schedule: [...p.schedule, { id: Date.now(), date: '', time: '', category: '작업준비', content: '' }] }))} className={CLASSES.btnGhost}><Plus size={14}/> 추가</button>}>
              <div className="border rounded-2xl overflow-hidden shadow-sm">
                <table className="w-full text-sm">
                  <thead className="bg-[#f8fafc] border-b">
                    <tr><th className={CLASSES.tableTh}>날짜</th><th className={CLASSES.tableTh}>시간</th><th className={CLASSES.tableTh}>분류</th><th className={CLASSES.tableTh}>내용</th><th className="w-16"></th></tr>
                  </thead>
                  <tbody>{formData.schedule.map(s => (
                    <tr key={s.id} className="border-b last:border-0 font-bold text-slate-600 bg-white">
                      <td className={CLASSES.tableTd}><input value={s.date} onChange={e => setFormData({...formData, schedule: formData.schedule.map(i => i.id === s.id ? {...i, date: e.target.value} : i)})} className="w-full text-center outline-none bg-transparent" placeholder="MMDD"/></td>
                      <td className={CLASSES.tableTd}><input value={s.time} onChange={e => setFormData({...formData, schedule: formData.schedule.map(i => i.id === s.id ? {...i, time: e.target.value} : i)})} className="w-full text-center outline-none bg-transparent" placeholder="HHMM"/></td>
                      <td className={CLASSES.tableTd}><select value={s.category} onChange={e => setFormData({...formData, schedule: formData.schedule.map(i => i.id === s.id ? {...i, category: e.target.value} : i)})} className="bg-transparent outline-none w-full text-center font-black">{CATEGORIES.map(cat => <option key={cat}>{cat}</option>)}</select></td>
                      <td className="p-3 px-6 text-left"><input value={s.content} onChange={e => setFormData({...formData, schedule: formData.schedule.map(i => i.id === s.id ? {...i, content: e.target.value} : i)})} className="w-full outline-none bg-transparent"/></td>
                      <td className="p-3 text-center"><button onClick={() => setFormData(p => ({ ...p, schedule: p.schedule.filter(i => i.id !== s.id) }))} className="text-red-400 hover:scale-110"><Trash2 size={16}/></button></td>
                    </tr>
                  ))}</tbody>
                </table>
              </div>
            </SectionContainer>

            <SectionContainer title="세정제 정보" icon={<Beaker size={18}/>} action={<button onClick={() => setFormData(p => ({ ...p, chemicals: [...p.chemicals, { id: Date.now(), name: '', amount: '', desc: '' }] }))} className={CLASSES.btnGhost}><Plus size={14}/> 추가</button>}>
               <div className="space-y-4">{formData.chemicals.map(c => (
                <div key={c.id} className="grid grid-cols-12 gap-4 bg-[#f8fafc] p-4 rounded-2xl border items-end shadow-sm">
                  <FormField label="약품명" className="col-span-5"><input value={c.name} onChange={e => setFormData({...formData, chemicals: formData.chemicals.map(i => i.id === c.id ? {...i, name: e.target.value} : i)})} className="inno-input bg-white"/></FormField>
                  <FormField label="소모량" className="col-span-2"><input value={c.amount} onChange={e => setFormData({...formData, chemicals: formData.chemicals.map(i => i.id === c.id ? {...i, amount: e.target.value} : i)})} className="inno-input bg-white"/></FormField>
                  <FormField label="비고" className="col-span-4"><input value={c.desc} onChange={e => setFormData({...formData, chemicals: formData.chemicals.map(i => i.id === c.id ? {...i, desc: e.target.value} : i)})} className="inno-input bg-white"/></FormField>
                  <div className="col-span-1 pb-3 flex justify-center"><button onClick={() => setFormData(p => ({ ...p, chemicals: p.chemicals.filter(i => i.id !== c.id) }))} className="text-red-400"><Trash2 size={18}/></button></div>
                </div>
              ))}</div>
            </SectionContainer>

            <SectionContainer title="사업 개요" icon={<MessageSquare size={18}/>} action={<button onClick={() => runAI('overview')} disabled={loading.overview} className={CLASSES.btnBlue}><Sparkles size={14}/> AI 도우미</button>} loading={loading.overview}>
              <textarea rows={6} value={formData.overview} onChange={e => setFormData(p=>({...p, overview: e.target.value}))} className={`${CLASSES.input} h-48 leading-relaxed shadow-inner font-medium`} placeholder="사업 배경 및 목적을 입력하세요..." />
            </SectionContainer>

            <SectionContainer title="상세 공사 내역" icon={<ImageIcon size={18}/>} action={
              <div className="flex gap-2">
                <button onClick={() => runAI('batch-photos')} disabled={loading.photos || formData.photos.length === 0} className={CLASSES.btnGhost}><Wand2 size={14}/> 전체 AI 최적화</button>
                <label className={CLASSES.btnBlue}><Plus size={14}/> 사진 추가<input type="file" multiple className="hidden" accept="image/*" onChange={addPhotos}/></label>
              </div>
            } loading={loading.photos}>
              <div className="grid grid-cols-3 gap-8">{formData.photos.map((p, i) => (
                <div key={p.id} className="group bg-white border border-slate-200 rounded-[2rem] p-6 shadow-sm hover:shadow-xl transition-all">
                  <div className="aspect-[4/3] bg-slate-50 rounded-2xl border-2 border-dashed mb-4 overflow-hidden relative flex items-center justify-center font-black">
                    {p.url ? <img src={p.url} className="w-full h-full object-cover transition-all" style={{ transform: `rotate(${p.settings.rotate}deg) scale(${p.settings.zoom})` }} /> : <ImageIcon size={40} className="text-slate-200" />}
                    <div className="absolute inset-0 bg-black/40 opacity-0 group-hover:opacity-100 transition-opacity flex flex-col items-center justify-center gap-3">
                      <div className="flex gap-2">
                        <button onClick={() => { const arr = [...formData.photos]; if (i > 0) [arr[i], arr[i-1]] = [arr[i-1], arr[i]]; setFormData(v=>({...v, photos: arr})); }} disabled={i === 0} className="p-2 bg-white rounded-lg text-blue-600 disabled:opacity-30"><ArrowLeft size={18}/></button>
                        <button onClick={() => { setEditImgIdx(i); setModals(p=>({...p, editor: true})); }} className="p-2 bg-white rounded-lg text-slate-800 shadow-md font-black"><Settings size={18}/></button>
                        <button onClick={() => { const arr = [...formData.photos]; if (i < arr.length-1) [arr[i], arr[i+1]] = [arr[i+1], arr[i]]; setFormData(v=>({...v, photos: arr})); }} disabled={i === formData.photos.length - 1} className="p-2 bg-white rounded-lg text-blue-600 disabled:opacity-30"><ArrowRight size={18}/></button>
                      </div>
                      <button onClick={() => setFormData(v => ({ ...v, photos: v.photos.filter(it => it.id !== p.id) }))} className="p-2 bg-white rounded-lg text-red-500 shadow-md"><Trash2 size={18}/></button>
                    </div>
                  </div>
                  <div className="space-y-4">
                    <div className="flex gap-1 overflow-x-auto">{PHOTO_TAGS.map(cat => (<button key={cat.value} onClick={() => setFormData(v => ({ ...v, photos: v.photos.map(it => it.id === p.id ? { ...it, category: cat.value } : it) }))} className={`py-1.5 px-3 rounded-lg text-[9px] font-black ${p.category === cat.value ? "bg-blue-600 text-white shadow-sm" : "bg-white text-slate-400 border"}`}>{cat.label}</button>))}</div>
                    <textarea value={p.description} onChange={e => setFormData(v => ({ ...v, photos: v.photos.map(it => it.id === p.id ? { ...it, description: e.target.value } : it) }))} className="w-full bg-[#f8fafc] border border-slate-200 rounded-xl p-3 text-xs h-24 outline-none font-bold text-slate-700" placeholder="상황 설명을 기술하십시오..." />
                  </div>
                </div>
              ))}</div>
            </SectionContainer>

            <SectionContainer title="최종 보고서" icon={<ClipboardCheck size={18}/>} action={<button onClick={() => runAI('final')} disabled={loading.final} className={CLASSES.btnBlue}><Sparkles size={14}/> 종합 분석</button>} loading={loading.final}>
              <textarea rows={10} value={formData.finalConclusion} onChange={e => setFormData(p=>({...p, finalConclusion: e.target.value}))} className={`${CLASSES.input} h-64 resize-none`} placeholder="최종 분석 결론..." />
            </SectionContainer>
          </div>
        ) : (
          <div className="flex flex-col items-center gap-10 no-print">
            <button onClick={() => window.print()} className="px-12 py-6 bg-[#2d62ed] text-white rounded-full font-black shadow-2xl flex items-center gap-3 hover:scale-105 transition-all text-lg"><Printer size={24}/> 리포트 인쇄 실행</button>
            {/* 가상 페이퍼 캔버스 - 실제 종이처럼 보이게 함 */}
            <div className="bg-slate-500 p-12 rounded shadow-2xl max-h-[85vh] overflow-auto custom-scroll border-[10px] border-slate-700">
              <PrintLayout data={formData} settings={settings} isPreview={true} />
            </div>
          </div>
        )}
      </main>

      <div className="print-only"><PrintLayout data={formData} settings={settings} isPreview={false} /></div>

      {/* --- 모달 --- */}
      {modals.settings && (
        <div className={CLASSES.modalBackdrop}>
          <div className="bg-white w-full max-w-5xl rounded-[3.5rem] shadow-2xl flex flex-col h-[85vh] overflow-hidden animate-fade-in font-bold">
            <div className="p-10 text-center flex flex-col items-center bg-slate-50 relative border-b">
              <button onClick={() => setModals(p=>({...p, settings: false}))} className="absolute top-10 right-10 p-2 text-slate-400 hover:text-black"><X size={32}/></button>
              <div className="bg-blue-600 p-4 rounded-3xl mb-4 text-white shadow-xl"><Settings size={40}/></div>
              <h3 className="text-3xl font-black uppercase italic font-sans">System Configuration</h3>
            </div>
            <div className="flex-1 px-14 py-10 overflow-y-auto grid grid-cols-2 gap-12 cust-scroll">
              <div className="space-y-8">
                <FormField label="회사명"><input value={settings.companyName} onChange={e => setSettings({...settings, companyName: e.target.value})} className={CLASSES.input}/></FormField>
                <FormField label="회사 주소"><input value={settings.companyAddress} onChange={e => setSettings({...settings, companyAddress: e.target.value})} className={CLASSES.input}/></FormField>
                <div className="grid grid-cols-2 gap-4"><FormField label="전화"><input value={settings.companyPhone} onChange={e => setSettings({...settings, companyPhone: e.target.value})} className={CLASSES.input}/></FormField><FormField label="팩스"><input value={settings.companyFax} onChange={e => setSettings({...settings, companyFax: e.target.value})} className={CLASSES.input}/></FormField></div>
                <FormField label="로고 (PNG 투명 권장)"><div className="h-24 bg-slate-50 border-2 border-dashed flex items-center justify-center relative rounded-2xl">{settings.companyLogo ? <img src={settings.companyLogo} className="h-full object-contain p-2" /> : <ImageIcon size={32}/>}<label className="absolute inset-0 bg-black/20 opacity-0 hover:opacity-100 cursor-pointer flex items-center justify-center text-white text-[10px]">변경<input type="file" className="hidden" onChange={async e => setSettings({...settings, companyLogo: await optimizeImg(e.target.files[0], 400)})}/></label></div></FormField>
                <FormField label="Gemini API Key"><input type="password" value={settings.geminiKey} onChange={e => setSettings({...settings, geminiKey: e.target.value})} className={CLASSES.input}/></FormField>
              </div>
              <div className="space-y-8">
                <div className="grid grid-cols-2 gap-4"><FormField label="대표이사"><input value={settings.ceoName} onChange={e => setSettings({...settings, ceoName: e.target.value})} className={CLASSES.input}/></FormField><FormField label="직함"><input value={settings.ceoTitle} onChange={e => setSettings({...settings, ceoTitle: e.target.value})} className={CLASSES.input}/></FormField></div>
                <FormField label="대표자 직인 이미지"><div className="flex items-center gap-6"><div className="w-16 h-16 bg-white border flex items-center justify-center rounded-xl">{settings.ceoStamp && <img src={settings.ceoStamp} className="h-full object-contain" style={{mixBlendMode:'multiply'}} />}</div><input type="file" className="text-[10px]" onChange={async e => setSettings({...settings, ceoStamp: await optimizeImg(e.target.files[0], 200)})}/></div></FormField>
                <hr/><div className="grid grid-cols-2 gap-4"><FormField label="담당 엔지니어"><input value={settings.managerName} onChange={e => setSettings({...settings, managerName: e.target.value})} className={CLASSES.input}/></FormField><FormField label="직함"><input value={settings.managerTitle} onChange={e => setSettings({...settings, managerTitle: e.target.value})} className={CLASSES.input}/></FormField></div>
                <FormField label="담당자 직인/사인"><div className="flex items-center gap-6"><div className="w-16 h-16 bg-white border flex items-center justify-center rounded-xl">{settings.managerStamp && <img src={settings.managerStamp} className="h-full object-contain" style={{mixBlendMode:'multiply'}} />}</div><input type="file" className="text-[10px]" onChange={async e => setSettings({...settings, managerStamp: await optimizeImg(e.target.files[0], 200)})}/></div></FormField>
              </div>
              <div className="col-span-2 space-y-6 pt-10 border-t mt-6 bg-slate-50 p-8 rounded-[2rem]">
                <h4 className="text-sm font-black text-blue-600 uppercase italic">Print Header & Footer Editor</h4>
                <div className="grid grid-cols-2 gap-8">
                  <div className="space-y-6">
                    <FormField label="Print Header Left (날짜/시간)"><input value={settings.headerLeft} onChange={e => setSettings({...settings, headerLeft: e.target.value})} className={CLASSES.input}/></FormField>
                    <FormField label="Print Header Right (앱 이름)"><input value={settings.headerRight} onChange={e => setSettings({...settings, headerRight: e.target.value})} className={CLASSES.input}/></FormField>
                  </div>
                  <div className="space-y-6">
                    <FormField label="Report Title (중앙 제목)"><input value={settings.reportTitle} onChange={e => setSettings({...settings, reportTitle: e.target.value})} className={CLASSES.input}/></FormField>
                    <FormField label="Footer URL (하단 경로)"><input value={settings.footerUrl} onChange={e => setSettings({...settings, footerUrl: e.target.value})} className={CLASSES.input}/></FormField>
                  </div>
                </div>
                <div className="grid grid-cols-2 gap-8">
                   <FormField label="Footer Line 1 (주소)"><input value={settings.footerInfo1} onChange={e => setSettings({...settings, footerInfo1: e.target.value})} className={CLASSES.input}/></FormField>
                   <FormField label="Footer Line 2 (연락처)"><input value={settings.footerInfo2} onChange={e => setSettings({...settings, footerInfo2: e.target.value})} className={CLASSES.input}/></FormField>
                </div>
                <div className="flex gap-10 items-center pt-4">
                  <p className="text-[11px] text-slate-400 font-black">서명 권한 선택</p>
                  <label className="flex items-center gap-2 cursor-pointer"><input type="radio" checked={settings.footerTarget === 'CEO'} onChange={() => setSettings({...settings, footerTarget: 'CEO'})} className="w-5 h-5 accent-blue-600"/><span className="text-sm">대표이사</span></label>
                  <label className="flex items-center gap-2 cursor-pointer"><input type="radio" checked={settings.footerTarget === 'MANAGER'} onChange={() => setSettings({...settings, footerTarget: 'MANAGER'})} className="w-5 h-5 accent-blue-600"/><span className="text-sm">담당자</span></label>
                </div>
              </div>
            </div>
            <div className="p-10 bg-slate-50 border-t"><button onClick={() => { localStorage.setItem('inno_pro_key_v130_enc', encodeKey(settings.geminiKey)); setModals(p=>({...p, settings: false})); notify("설정 저장됨"); }} className="w-full py-6 bg-slate-900 text-white rounded-[2rem] shadow-xl hover:bg-black transition-all">완료 및 닫기</button></div>
          </div>
        </div>
      )}

      {modals.saveAs && (
        <div className={CLASSES.modalBackdrop}>
          <div className="bg-white w-full max-w-md rounded-[3rem] shadow-2xl p-12 text-center space-y-8 animate-in zoom-in-95">
            <div className="bg-[#2d62ed] w-20 h-20 rounded-[2rem] flex items-center justify-center text-white mx-auto shadow-xl"><HardDrive size={40}/></div>
            <h3 className="text-2xl font-black uppercase italic">Save Project As...</h3>
            <div className="text-left font-bold"><FormField label="파일명 입력"><div className="relative"><input value={fileName} onChange={e => setFileName(e.target.value)} className={CLASSES.input}/><span className="absolute right-6 top-1/2 -translate-y-1/2 text-slate-300 font-mono">.json</span></div></FormField></div>
            <div className="flex gap-4 font-black"><button onClick={() => setModals(p=>({...p, saveAs: false}))} className="flex-1 py-5 bg-slate-100 rounded-2xl">취소</button><button onClick={handleSaveAs} className="flex-1 py-5 bg-[#2d62ed] text-white rounded-2xl shadow-lg">저장</button></div>
          </div>
        </div>
      )}

      {modals.aiReview && (
        <div className={CLASSES.modalBackdrop}>
          <div className="bg-white w-full max-w-5xl rounded-[3.5rem] shadow-2xl overflow-hidden flex flex-col h-[80vh] border inno-bold animate-fade-in">
            <div className="p-8 border-b flex items-center justify-between bg-slate-50">
               <div className="flex items-center gap-4 font-black"><div className="bg-indigo-600 p-3 rounded-2xl text-white shadow-lg"><ArrowRightLeft size={28}/></div><h3 className="text-2xl text-slate-800">AI 분석 결과 비교</h3></div>
               <button onClick={() => setModals(p=>({...p, aiReview: false}))} className="p-2 font-bold"><X size={32}/></button>
            </div>
            <div className="flex-1 flex overflow-hidden">
               <div className="flex-1 p-10 border-r flex flex-col font-bold"><span className="inno-label font-bold text-slate-400">원본 내용</span><div className="flex-1 bg-slate-50 rounded-[2rem] p-8 text-slate-400 overflow-y-auto italic whitespace-pre-wrap leading-relaxed">{aiResult.original}</div></div>
               <div className="flex-1 p-10 flex flex-col bg-indigo-50/20 font-bold font-sans"><span className="inno-label text-indigo-600 font-bold">AI 제안 내용</span><div className="flex-1 bg-white border-2 border-indigo-100 rounded-[2rem] p-8 text-slate-800 overflow-y-auto leading-[1.8] shadow-xl whitespace-pre-wrap">{aiResult.suggested}</div></div>
            </div>
            <div className="p-8 bg-slate-50 border-t flex justify-end gap-5 font-black">
              <button onClick={() => setModals(p=>({...p, aiReview: false}))} className="px-10 py-5 bg-white border rounded-[1.5rem]">취소</button>
              <button onClick={() => { setFormData(p=>({...p, [aiResult.field]: aiResult.suggested})); setModals(p=>({...p, aiReview: false})); notify("반영되었습니다."); }} className="px-14 py-5 bg-indigo-600 text-white rounded-[1.5rem] shadow-xl">내용 적용하기</button>
            </div>
          </div>
        </div>
      )}

      {modals.editor && editImgIdx !== null && (
        <div className="fixed inset-0 z-[12000] bg-black/95 backdrop-blur-xl flex items-center justify-center p-6">
          <div className="bg-white w-full max-w-5xl rounded-[3.5rem] overflow-hidden shadow-2xl flex h-[85vh] animate-fade-in font-bold">
            <div className="flex-1 bg-slate-900 relative flex items-center justify-center p-10 overflow-hidden">
                <img src={formData.photos[editImgIdx].url} className="max-h-full object-contain shadow-2xl" style={{ transform: `rotate(${formData.photos[editImgIdx].settings.rotate}deg) scale(${formData.photos[editImgIdx].settings.zoom})` }} />
                <button onClick={() => setModals(p=>({...p, editor: false}))} className="absolute top-10 right-10 p-4 bg-white/10 rounded-full text-white font-bold"><X size={28}/></button>
            </div>
            <div className="w-80 p-10 bg-white flex flex-col justify-between font-black font-sans">
              <div className="space-y-8">
                <h3 className="text-2xl font-black uppercase italic border-b pb-4">Precision Fix</h3>
                <div className="space-y-6">
                  <label className="text-[10px] text-slate-400 block font-black">ZOOM CONTROL</label>
                  <input type="range" min="0.5" max="3.5" step="0.1" value={formData.photos[editImgIdx].settings.zoom} onChange={e => setFormData({...formData, photos: formData.photos.map((pt, i) => i === editImgIdx ? {...pt, settings: {...pt.settings, zoom: parseFloat(e.target.value)}} : pt)})} className="w-full accent-blue-600"/>
                  <label className="text-[10px] text-slate-400 block mt-4 font-black">ROTATION</label>
                  <input type="range" min="0" max="360" step="90" value={formData.photos[editImgIdx].settings.rotate} onChange={e => setFormData({...formData, photos: formData.photos.map((pt, i) => i === editImgIdx ? {...pt, settings: {...pt.settings, rotate: parseInt(e.target.value)}} : pt)})} className="w-full accent-blue-600"/>
                </div>
              </div>
              <button onClick={() => setModals(p=>({...p, editor: false}))} className="w-full py-6 bg-blue-600 text-white rounded-[2rem] shadow-xl">편집 완료</button>
            </div>
          </div>
        </div>
      )}
    </div>
  );
}

/** 🖨️ 인쇄용 레이아웃 컴포넌트 (깨짐 방지 및 정밀 조정 완료) */
function PrintLayout({ data, settings, isPreview }) {
  const stamp = settings.footerTarget === 'CEO' ? settings.ceoStamp : settings.managerStamp;
  const nameTxt = settings.footerTarget === 'CEO' ? `${settings.ceoName} ${settings.ceoTitle}` : `${settings.managerName} ${settings.managerTitle}`;
  
  return (
    <div className={isPreview ? "paper-canvas p-[20mm] text-left" : "print-container p-0 text-left"}>
      {/* 종이 가장자리 텍스트 배치 */}
      <div className={`${CLASSES.edgeText} print-header-left`}>{settings.headerLeft}</div>
      <div className={`${CLASSES.edgeText} print-header-right text-right`}>{settings.headerRight}</div>
      <div className={`${CLASSES.edgeText} print-footer-url text-center w-full left-0`}>{settings.footerUrl}</div>

      <div className="flex justify-between items-center border-b-[6px] border-slate-900 pb-6 mb-12">
        <div className="flex items-center gap-6 flex-1 overflow-hidden">
          <div className="h-16 flex items-center shrink-0">
            {settings.companyLogo ? 
              <img src={settings.companyLogo} className="h-full object-contain mix-blend-multiply" /> : 
              <div className="w-12 h-12 bg-blue-600 rounded-lg flex items-center justify-center text-white font-black text-xl font-sans">IS</div>}
          </div>
          <h1 className="header-title-text italic font-sans">{settings.reportTitle}</h1>
        </div>
        <div className="doc-ref-box">
          <p className="text-[10px] text-slate-400 font-bold uppercase tracking-widest shrink-0">Doc Reference</p>
          <p className="text-[13px] font-mono font-black shrink-0">{data.docNo}</p>
        </div>
      </div>

      <div className="text-center py-12 mb-12 bg-slate-50 border border-slate-200">
        <h2 className="text-3xl font-black mb-2 uppercase tracking-tight">{data.project || 'PROJECT NAME'}</h2>
        <p className="text-slate-500 text-[11px] tracking-[0.6em] uppercase font-bold">{data.date} / TECHNICAL COMPLETION REPORT</p>
      </div>

      <table className="w-full mb-12 border-collapse border border-slate-200">
        <tbody>
          <tr>
            <th className="w-36 table-h">Client</th>
            <td className="table-c">{data.client || "-"}</td>
            <th className="w-36 table-h">Contact</th>
            <td className="table-c">{data.clientContact || "-"}</td>
          </tr>
          <tr>
            <th className="table-h">Equipment</th>
            <td className="table-c">{data.equipmentName || "-"}</td>
            <th className="table-h">Date</th>
            <td className="table-c">{data.date || "-"}</td>
          </tr>
          <tr>
            <th className="table-h">Specifications</th>
            <td colSpan="3" className="table-c">{data.equipmentSpec || "-"}</td>
          </tr>
        </tbody>
      </table>

      <div className="print-section avoid-bk">
        <h3 className={CLASSES.printTitleBar}>1. Chemical Specifications</h3>
        <table className="w-full border-collapse border border-slate-200">
          <thead><tr className="bg-slate-900 text-white text-[10px]"><th className="p-3 text-left border-r border-slate-700 uppercase">Product Name</th><th className="p-3 w-28 text-center border-r border-slate-700 uppercase">Amount</th><th className="p-3 text-left uppercase">Note</th></tr></thead>
          <tbody className="table-c">{data.chemicals.map(c => (<tr key={c.id} className="border-t border-slate-200"><td className="p-3 border-r border-slate-200 font-bold">{c.name}</td><td className="p-3 text-center border-r border-slate-200 font-black">{c.amount}</td><td className="p-3">{c.desc}</td></tr>))}</tbody>
        </table>
      </div>

      <div className="print-section avoid-bk">
        <h3 className={CLASSES.printTitleBar}>2. Operation Work Schedule</h3>
        <table className="w-full border-collapse border border-slate-200">
          <thead><tr className="bg-slate-900 text-white text-[10px]"><th className="p-3 text-center border-r border-slate-700">DATE</th><th className="p-3 text-center border-r border-slate-700">TIME</th><th className="p-3 text-center border-r border-slate-700">CATEGORY</th><th className="p-3 text-left">CONTENT</th></tr></thead>
          <tbody className="table-c">{data.schedule.map(s => (<tr key={s.id} className="border-t border-slate-200"><td className="p-3 text-center border-r border-slate-200">{s.date}</td><td className="p-3 text-center border-r border-slate-200">{s.time}</td><td className="p-3 text-center border-r border-slate-200 font-black">{s.category}</td><td className="p-3">{s.content}</td></tr>))}</tbody>
        </table>
      </div>

      <div className="print-section avoid-bk">
        <h3 className={CLASSES.printTitleBar}>3. Project Summary</h3>
        <div className="box-summary-style font-medium">{data.overview || "기록된 데이터가 없습니다."}</div>
      </div>

      <div className="print-section">
        <h3 className={CLASSES.printTitleBar}>4. Photographic Evidence Archive</h3>
        <div className="grid grid-cols-2 gap-8">
            {data.photos.map(p => (
            <div key={p.id} className="space-y-4 avoid-bk border border-slate-100 p-5 bg-slate-50/50 rounded-2xl">
                <div className="aspect-[4/3] border-2 border-slate-200 overflow-hidden rounded-xl bg-white relative shadow-sm">
                <img src={p.url} className="w-full h-full object-cover" style={{ transform: `rotate(${p.settings.rotate}deg) scale(${p.settings.zoom})` }} />
                </div>
                <div className="px-1"><p className="text-[10px] text-blue-600 font-black uppercase mb-1 tracking-tighter">[{p.category}]</p><p className="text-[12px] leading-tight text-slate-800 font-bold">{p.description || "-"}</p></div>
            </div>
            ))}
        </div>
      </div>

      <div className="print-section avoid-bk">
        <h3 className={CLASSES.printTitleBar}>5. Technical Conclusion</h3>
        <div className="conclusion-box-style font-black italic">{data.finalConclusion || "최종 분석 결과 없음"}</div>
      </div>

      <div className="mt-20 pt-10 border-t-2 border-slate-900 flex justify-between items-center relative font-sans">
        <div className="text-[11px] text-slate-500 space-y-1 font-bold"><p>{settings.footerInfo1}</p><p>{settings.footerInfo2}</p></div>
        <div className="text-center relative pr-10">
          <div className="w-80 border-b-2 border-slate-900 mb-2"></div>
          <p className="text-[16px] font-black uppercase tracking-tight">{settings.companyName} {nameTxt} (인)</p>
          {stamp && <img src={stamp} className="absolute -top-16 right-0 w-28 h-28 object-contain img-mask" style={{ display: 'block', backgroundColor: 'transparent' }} />}
        </div>
      </div>
    </div>
  );
}