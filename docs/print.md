import React, { useState, useEffect, useRef } from 'react';
import { 
  Plus, Trash2, Camera, Wand2, FileText, Settings, Download, Upload, 
  Printer, RotateCw, ZoomIn, Sun, Contrast, Save, CheckCircle, ChevronLeft, ChevronRight,
  Info, Beaker, Calendar, Image as ImageIcon, MessageSquare, ShieldCheck,
  Move, Maximize, X, FolderOpen, Database, LayoutGrid, ClipboardList,
  User, Building2, Key, Bell, Globe, Cpu, FileSpreadsheet, Search, ChevronDown, RefreshCw,
  HardDrive, ClipboardCheck, Sparkles, ArrowRightLeft, Check, AlertCircle, Loader2,
  ArrowLeft, ArrowRight
} from 'lucide-react';

// --- 스타일 상수 (코드 비대화 방지 및 렌더링 최적화) ---
const STYLES = {
  card: "bg-white rounded-[1.5rem] shadow-xl border border-slate-200 p-8 relative overflow-hidden",
  input: "w-full bg-[#f8fafc] border border-slate-200 rounded-xl px-5 py-3.5 focus:ring-2 focus:ring-blue-500 outline-none font-bold text-slate-700 shadow-sm transition-all",
  label: "text-[11px] font-bold text-slate-400 ml-1 uppercase tracking-tight mb-2 block",
  btnBlue: "flex items-center gap-2 bg-[#2d62ed] hover:bg-blue-700 text-white px-5 py-2.5 rounded-xl text-xs font-black transition-all shadow-md active:scale-95 disabled:opacity-50",
  btnGhost: "flex items-center gap-2 bg-slate-50 hover:bg-slate-100 text-slate-500 px-4 py-2 rounded-xl text-xs font-bold border border-slate-200 transition-all",
  tableTh: "px-6 py-4 text-center border-r border-slate-100 text-slate-500 font-black uppercase text-[10px] tracking-wider",
  tableTd: "p-2 border-r border-slate-100 text-sm font-bold text-slate-600",
  printH2: "text-[14px] font-black bg-slate-900 text-white inline-block px-6 py-2 rounded-r-full mb-6 uppercase",
  modalOverlay: "fixed inset-0 z-[10000] bg-black/70 backdrop-blur-md p-4 flex items-center justify-center overflow-hidden"
};

const standardCategories = ['작업준비', 'Loop구성', '세정제 충전', '순환세정', '역방향 세정', 'Drain', 'Rinse', '폐수 회수', '기타'];
const photoCategories = [
  { label: 'Before (전)', value: 'Before', color: 'bg-red-500' },
  { label: 'Process (중)', value: 'Process', color: 'bg-amber-500' },
  { label: 'Final (후)', value: 'Final', color: 'bg-emerald-500' },
  { label: 'Other (기타)', value: 'Other', color: 'bg-slate-500' }
];

// --- 유틸리티 함수 ---
const encodeKey = (str) => { if (!str) return null; try { return btoa(encodeURIComponent(str.trim())); } catch(e) { return null; } };
const decodeKey = (str) => { if (!str) return null; try { return decodeURIComponent(atob(str)); } catch(e) { try { return atob(str); } catch(e2) { return null; } } };

// 이미지 최적화 (PNG 투명도 완벽 보존)
const optimizeImage = (file, maxWidth = 1000) => {
  return new Promise((resolve) => {
    const reader = new FileReader();
    reader.readAsDataURL(file);
    reader.onload = (e) => {
      const img = new Image();
      img.src = e.target.result;
      img.onload = () => {
        const canvas = document.createElement('canvas');
        let w = img.width, h = img.height;
        if (w > maxWidth) { h *= maxWidth / w; w = maxWidth; }
        canvas.width = w; canvas.height = h;
        const ctx = canvas.getContext('2d');
        ctx.clearRect(0, 0, w, h); 
        ctx.drawImage(img, 0, 0, w, h);
        const mimeType = file.type === 'image/png' ? 'image/png' : 'image/jpeg';
        resolve(canvas.toDataURL(mimeType, 0.9));
      };
    };
  });
};

/**
 * 🔥 labtest.html 방식: 3단계 자동 복구 AI 호출 엔진
 */
const generateWithAutoFallback = async (activeKey, requestBody) => {
  const models = ["gemini-2.0-flash-exp", "gemini-1.5-flash", "gemini-1.5-pro"];
  
  for (const model of models) {
    try {
      const url = `https://generativelanguage.googleapis.com/v1beta/models/${model}:generateContent?key=${activeKey}`;
      const res = await fetch(url, { method: 'POST', body: JSON.stringify(requestBody), headers: { 'Content-Type': 'application/json' } });
      const json = await res.json();
      if (!json.error) return json;
    } catch (e) { console.warn(`${model} 시도 실패`); }
  }

  // 자동 탐색 시도
  try {
    const listRes = await fetch(`https://generativelanguage.googleapis.com/v1beta/models?key=${activeKey}`);
    const listJson = await listRes.json();
    const viable = listJson.models?.find(m => m.supportedGenerationMethods?.includes("generateContent"));
    if (viable) {
      const url = `https://generativelanguage.googleapis.com/v1beta/${viable.name}:generateContent?key=${activeKey}`;
      const res = await fetch(url, { method: 'POST', body: JSON.stringify(requestBody), headers: { 'Content-Type': 'application/json' } });
      return await res.json();
    }
  } catch (e) { console.error("Discovery Failed"); }

  throw new Error("AI 연결 실패: API 키 또는 네트워크 상태를 확인하세요.");
};

// --- 서브 컴포넌트 ---
const Field = ({ label, children, className = "" }) => (
  <div className={`space-y-1 ${className}`}>
    <label className={STYLES.label}>{label}</label>
    {children}
  </div>
);

const Section = ({ title, icon, action, children, loading }) => (
  <section className={STYLES.card}>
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
          <p className="text-blue-600 text-xs font-black uppercase tracking-widest font-sans">AI 분석 중...</p>
        </div>
      )}
    </div>
  </section>
);

export default function App() {
  const [viewMode, setViewMode] = useState('input');
  const [loading, setLoading] = useState(false);
  const [notification, setNotification] = useState(null); 
  
  const [isSettingsOpen, setIsSettingsOpen] = useState(false);
  const [isEditorOpen, setIsEditorOpen] = useState(false);
  const [isSaveAsModalOpen, setIsSaveAsModalOpen] = useState(false);
  const [isAiReviewOpen, setIsAiReviewOpen] = useState(false);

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
    managerName: '', managerTitle: '현장소장', managerStamp: null, footerTarget: 'CEO'
  });

  const [aiReviewData, setAiReviewData] = useState({ original: '', suggested: '', field: '', title: '' });
  const [saveFileName, setSaveFileName] = useState('');
  const [editingImageIdx, setEditingImageIdx] = useState(null);
  const fileInputRef = useRef(null);

  useEffect(() => {
    const savedKeyEnc = localStorage.getItem('gemini_api_key_v5_enc');
    if (savedKeyEnc) {
      const decoded = decodeKey(savedKeyEnc);
      if (decoded) setSettings(p => ({ ...p, geminiKey: decoded }));
    }
  }, []);

  useEffect(() => {
    const d = new Date(formData.date);
    const yy = d.getFullYear().toString().substring(2);
    const mm = (d.getMonth() + 1).toString().padStart(2, '0');
    const dd = d.getDate().toString().padStart(2, '0');
    setFormData(prev => ({ ...prev, docNo: `Inno 제${yy}-${mm}${dd}01호` }));
    if (!saveFileName || !saveFileName.includes('Inno')) {
      setSaveFileName(`Inno_Report_${yy}${mm}${dd}`);
    }
  }, [formData.date]);

  const notify = (text, type = 'success') => { 
    setNotification({ text, type }); 
    setTimeout(() => setNotification(null), 3500); 
  };

  const handleInputChange = (field, value) => setFormData(p => ({ ...p, [field]: value }));
  const handleOpenProject = () => fileInputRef.current?.click();

  const handleFileChange = (e) => {
    const file = e.target.files[0];
    if (!file) return;
    const reader = new FileReader();
    reader.onload = (ev) => {
      try {
        setFormData(JSON.parse(ev.target.result));
        notify("프로젝트 로드 완료");
      } catch (err) { notify("파일 형식이 잘못되었습니다.", "error"); }
    };
    reader.readAsText(file);
    e.target.value = '';
  };

  /**
   * ✅ 경로 지정이 가능한 '다른 이름으로 저장' 기능
   */
  const handleSaveAs = async () => {
    const jsonString = JSON.stringify(formData, null, 2);
    const blob = new Blob([jsonString], { type: 'application/json' });
    const finalFileName = `${saveFileName}.json`;

    if ('showSaveFilePicker' in window) {
      try {
        const handle = await window.showSaveFilePicker({
          suggestedName: finalFileName,
          types: [{
            description: 'Inno Sense Pro Report File',
            accept: { 'application/json': ['.json'] },
          }],
        });
        const writable = await handle.createWritable();
        await writable.write(blob);
        await writable.close();
        notify("지정된 폴더에 저장되었습니다.");
        setIsSaveAsModalOpen(false);
      } catch (err) {
        if (err.name === 'AbortError') return;
        notify("저장 중 오류 발생: " + err.message, "error");
      }
    } else {
      // Fallback for browsers that don't support the API
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = finalFileName;
      a.click();
      URL.revokeObjectURL(url);
      notify("브라우저 환경에 따라 다운로드 폴더로 저장되었습니다.");
      setIsSaveAsModalOpen(false);
    }
  };

  const handleSaveSettings = () => {
    localStorage.setItem('gemini_api_key_v5_enc', encodeKey(settings.geminiKey) || '');
    setIsSettingsOpen(false);
    notify("환경 설정이 저장되었습니다.");
  };

  const runAIAssistant = async (type) => {
    setLoading(true);
    const activeKey = settings.geminiKey || decodeKey(localStorage.getItem('gemini_api_key_v5_enc'));
    if (!activeKey) { notify("API Key를 먼저 설정해 주세요.", "error"); setIsSettingsOpen(true); setLoading(false); return; }

    const sys = "화학 세정 전문가로서 공학적인 전문 문장을 생성하십시오. 마크다운 기호 금지.";
    try {
      if (type === 'overview') {
        const chem = formData.chemicals.map(c => `- ${c.name}: ${c.desc}`).join('\n');
        const prompt = `설비: ${formData.equipmentName}\n약품: ${chem}\n초안: ${formData.overview}\n전문적인 사업 개요로 작성해줘.`;
        const res = await generateWithAutoFallback(activeKey, { contents: [{ parts: [{ text: prompt }] }], systemInstruction: { parts: [{ text: sys }] } });
        setAiReviewData({ original: formData.overview, suggested: res.candidates[0].content.parts[0].text.trim(), field: 'overview', title: '사업 개요 AI 기술 분석' });
        setIsAiReviewOpen(true);
      } else if (type === 'final-analysis') {
        const ph = formData.photos.map(p => `[${p.category}] ${p.description}`).join('\n');
        const prompt = `사진 설명:\n${ph}\n위 내용을 바탕으로 최종 기술 성과 보고서를 작성해줘.`;
        const res = await generateWithAutoFallback(activeKey, { contents: [{ parts: [{ text: prompt }] }], systemInstruction: { parts: [{ text: sys }] } });
        setAiReviewData({ original: formData.finalConclusion, suggested: res.candidates[0].content.parts[0].text.trim(), field: 'finalConclusion', title: '최종 성과 종합 분석' });
        setIsAiReviewOpen(true);
      } else if (type === 'batch-photos') {
        const descriptions = formData.photos.map((p, i) => `${i + 1}. [${p.category}] ${p.description}`).join('\n');
        const prompt = `다음 사진 설명 목록을 전문 기술 문구로 다듬어 JSON 배열로 출력해줘: ["문구1", "문구2"] 형식.\n입력:\n${descriptions}`;
        const res = await generateWithAutoFallback(activeKey, { contents: [{ parts: [{ text: prompt }] }] });
        const cleanJson = res.candidates[0].content.parts[0].text.replace(/```json/g, '').replace(/```/g, '').trim();
        const parsed = JSON.parse(cleanJson);
        if (Array.isArray(parsed)) {
          setFormData(prev => ({ ...prev, photos: prev.photos.map((p, i) => ({ ...p, description: parsed[i] || p.description })) }));
          notify("전체 사진 설명 최적화 완료");
        }
      }
    } catch (e) { notify(e.message, "error"); }
    finally { setLoading(false); }
  };

  const onPhotoUpload = async (e) => {
    const files = Array.from(e.target.files);
    setLoading(true);
    try {
      const newOnes = await Promise.all(files.map(async file => ({
        id: crypto.randomUUID(), url: await optimizeImage(file), category: 'Before', description: '',
        settings: { rotate: 0, zoom: 1, x: 0, y: 0, brightness: 100, contrast: 100 }
      })));
      setFormData(p => ({ ...p, photos: [...p.photos, ...newOnes] }));
    } finally { setLoading(false); }
  };

  const movePhoto = (idx, dir) => {
    const arr = [...formData.photos];
    const target = idx + dir;
    if (target < 0 || target >= arr.length) return;
    [arr[idx], arr[target]] = [arr[target], arr[idx]];
    setFormData(p => ({ ...p, photos: arr }));
  };

  return (
    <div className="min-h-screen bg-[#f3f7fa] text-slate-900 font-sans pb-20 overflow-x-hidden font-bold">
      <input type="file" ref={fileInputRef} className="hidden" accept=".json" onChange={handleFileChange} />
      
      {notification && (
        <div className={`fixed bottom-10 left-1/2 -translate-x-1/2 z-[11000] flex items-center gap-3 px-8 py-4 rounded-2xl shadow-2xl animate-in slide-in-from-bottom-5 duration-300 font-black ${notification.type === 'success' ? 'bg-[#2d62ed] text-white' : 'bg-red-600 text-white'}`}>
          {notification.type === 'success' ? <CheckCircle size={20} /> : <AlertCircle size={20} />}
          <span>{notification.text}</span>
        </div>
      )}

      {/* 헤더 */}
      <header className="bg-white px-8 py-3 flex items-center justify-between border-b sticky top-0 z-[500] shadow-sm no-print">
        <div className="flex items-center gap-2">
          <div className="bg-[#2d62ed] p-1.5 rounded-lg shadow-md"><ShieldCheck className="text-white w-5 h-5" /></div>
          <div><h1 className="text-lg font-black italic uppercase leading-none">INNO SENSE</h1><p className="text-[9px] text-[#2d62ed]">Report Professional AI</p></div>
        </div>
        <div className="flex bg-[#f0f4f8] p-1 rounded-full border shadow-inner">
          <button onClick={() => setViewMode('input')} className={`px-8 py-2 rounded-full text-xs font-black transition-all ${viewMode === 'input' ? 'bg-white text-[#2d62ed] shadow-sm' : 'text-slate-400'}`}>DATA INPUT</button>
          <button onClick={() => setViewMode('preview')} className={`px-8 py-2 rounded-full text-xs font-black transition-all ${viewMode === 'preview' ? 'bg-white text-[#2d62ed] shadow-sm' : 'text-slate-400'}`}>PREVIEW & PRINT</button>
        </div>
        <div className="flex items-center gap-3">
          <button onClick={handleOpenProject} className={STYLES.btnGhost}><FolderOpen size={16} /> 열기</button>
          <button onClick={() => setIsSaveAsModalOpen(true)} className={STYLES.btnBlue}><Save size={16} /> 저장</button>
          <button onClick={() => setIsSettingsOpen(true)} className="p-2.5 text-slate-400 hover:bg-slate-100 rounded-xl transition-all"><Settings size={20} /></button>
        </div>
      </header>

      <main className="max-w-[1400px] mx-auto mt-8 px-10 space-y-10 animate-in fade-in duration-500">
        {viewMode === 'input' ? (
          <>
            <Section title="기본 공사 정보" icon={<ClipboardList size={18}/>}>
              <div className="grid grid-cols-4 gap-6 font-bold">
                <Field label="보고서 작성일"><input type="date" value={formData.date} onChange={e => handleInputChange('date', e.target.value)} className={STYLES.input}/></Field>
                <Field label="문서번호"><div className="bg-[#f0f6ff] border border-blue-100 rounded-xl px-5 py-3.5 text-[#2d62ed] shadow-sm font-mono uppercase">{formData.docNo}</div></Field>
                <Field label="고객사"><input value={formData.client} onChange={e => handleInputChange('client', e.target.value)} placeholder="회사명" className={STYLES.input}/></Field>
                <Field label="고객 담당자"><input value={formData.clientContact} onChange={e => handleInputChange('clientContact', e.target.value)} placeholder="성함" className={STYLES.input}/></Field>
                <Field label="공사명" className="col-span-3"><input value={formData.project} onChange={e => handleInputChange('project', e.target.value)} placeholder="프로젝트 제목" className={STYLES.input}/></Field>
                <Field label="설비명"><input value={formData.equipmentName} onChange={e => handleInputChange('equipmentName', e.target.value)} placeholder="설비 명칭" className={STYLES.input}/></Field>
                <Field label="설비 규격" className="col-span-4"><textarea rows={3} value={formData.equipmentSpec} onChange={e => handleInputChange('equipmentSpec', e.target.value)} className={`${STYLES.input} resize-none`}/></Field>
              </div>
            </Section>

            <Section title="공사 일정표" icon={<Calendar size={18}/>} action={<button onClick={() => setFormData(p => ({ ...p, schedule: [...p.schedule, { id: Date.now(), date: '', time: '', category: '작업준비', content: '' }] }))} className={STYLES.btnGhost}><Plus size={14}/> 추가</button>}>
              <div className="border rounded-2xl overflow-hidden shadow-inner">
                <table className="w-full text-sm">
                  <thead className="bg-[#f8fafc] border-b">
                    <tr><th className={STYLES.tableTh}>날짜</th><th className={STYLES.tableTh}>시간</th><th className={STYLES.tableTh}>분류</th><th className={STYLES.tableTh}>내용</th><th className="w-16"></th></tr>
                  </thead>
                  <tbody>
                    {formData.schedule.map(s => (
                      <tr key={s.id} className="border-b last:border-0 font-bold text-slate-600">
                        <td className={STYLES.tableTd}><input placeholder="1225" value={s.date} onChange={e => updateSchedule(s.id, 'date', e.target.value)} className="w-full text-center outline-none bg-transparent font-bold"/></td>
                        <td className={STYLES.tableTd}><input placeholder="1430" value={s.time} onChange={e => updateSchedule(s.id, 'time', e.target.value)} className="w-full text-center outline-none bg-transparent font-bold"/></td>
                        <td className={STYLES.tableTd}><select value={s.category} onChange={e => handleInputChange('schedule', formData.schedule.map(item => item.id === s.id ? {...item, category: e.target.value} : item))} className="w-full bg-transparent outline-none font-bold">{standardCategories.map(cat => <option key={cat} value={cat}>{cat}</option>)}</select></td>
                        <td className="p-2 px-4 text-left"><input value={s.content} onChange={e => handleInputChange('schedule', formData.schedule.map(item => item.id === s.id ? {...item, content: e.target.value} : item))} className="w-full outline-none bg-transparent"/></td>
                        <td className="p-2 text-center"><button onClick={() => setFormData(p => ({ ...p, schedule: p.schedule.filter(i => i.id !== s.id) }))} className="text-red-300 hover:text-red-500 font-bold"><Trash2 size={16}/></button></td>
                      </tr>
                    ))}
                  </tbody>
                </table>
              </div>
            </Section>

            {/* 세정제 정보 */}
            <Section title="세정제 정보" icon={<Beaker size={18}/>} action={<button onClick={() => setFormData(p => ({ ...p, chemicals: [...p.chemicals, { id: Date.now(), name: '', amount: '', desc: '' }] }))} className={STYLES.btnGhost}><Plus size={14}/> 추가</button>}>
              <div className="space-y-4 font-bold">
                {formData.chemicals.map((c, i) => (
                  <div key={c.id} className="grid grid-cols-12 gap-4 bg-[#f8fafc] p-4 rounded-2xl border items-end shadow-sm">
                    <Field label="제품명" className="col-span-4"><input value={c.name} onChange={e => setFormData({...formData, chemicals: formData.chemicals.map(item => item.id === c.id ? {...item, name: e.target.value} : item)})} className={`${STYLES.input} bg-white font-black`}/></Field>
                    <Field label="소모량" className="col-span-2"><input value={c.amount} onChange={e => setFormData({...formData, chemicals: formData.chemicals.map(item => item.id === c.id ? {...item, amount: e.target.value} : item)})} className={`${STYLES.input} bg-white`}/></Field>
                    <Field label="설명" className="col-span-5"><input value={c.desc} onChange={e => setFormData({...formData, chemicals: formData.chemicals.map(item => item.id === c.id ? {...item, desc: e.target.value} : item)})} className={`${STYLES.input} bg-white`}/></Field>
                    <div className="col-span-1 flex justify-center pb-2"><button onClick={() => setFormData(p => ({ ...p, chemicals: p.chemicals.filter(item => item.id !== c.id) }))} className="text-red-300 hover:text-red-500 font-bold"><Trash2 size={18}/></button></div>
                  </div>
                ))}
              </div>
            </Section>

            {/* 사업 개요 */}
            <Section title="사업 개요" icon={<MessageSquare size={18}/>} action={<button onClick={() => runAIAssistant('overview')} disabled={loading} className={STYLES.btnBlue}><Wand2 size={14}/> AI 도우미</button>} isLoading={loading}>
              <textarea rows={6} value={formData.overview} onChange={e => handleInputChange('overview', e.target.value)} className={`${STYLES.input} h-48 leading-relaxed shadow-inner resize-none font-bold`} />
            </Section>

            {/* 상세 공사 내역 */}
            <Section title="상세 공사 내역" icon={<ImageIcon className="text-purple-500 w-5 h-5" />} 
              action={
                <div className="flex gap-2">
                  <button onClick={() => runAIAssistant('batch-photos')} disabled={loading || formData.photos.length === 0} className="flex items-center gap-2 bg-purple-50 hover:bg-purple-100 text-purple-600 px-5 py-2.5 rounded-xl text-xs font-black border border-purple-200 transition-all shadow-sm">
                    <Wand2 size={14} className={loading ? "animate-spin" : ""} /> 설명 전체 AI 최적화
                  </button>
                  <label className={STYLES.btnBlue}><Plus size={14}/> 사진 추가<input type="file" multiple className="hidden" accept="image/*" onChange={onPhotoUpload}/></label>
                </div>
              }
            >
              <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                {formData.photos.map((p, i) => (
                  <div key={p.id} className="group bg-[#f8fafc] border rounded-[2rem] p-6 shadow-sm hover:shadow-xl transition-all">
                    <div className="aspect-[4/3] bg-white rounded-2xl border-2 border-dashed mb-4 overflow-hidden relative flex items-center justify-center">
                      {p.url ? <img src={p.url} className="w-full h-full object-cover transition-all" style={{ transform: `rotate(${p.settings.rotate}deg) scale(${p.settings.zoom}) translate(${p.settings.x}px, ${p.settings.y}px)`, filter: `brightness(${p.settings.brightness}%) contrast(${p.settings.contrast}%)` }} /> : <ImageIcon size={40} className="text-slate-200" />}
                      <div className="absolute inset-0 bg-black/40 opacity-0 group-hover:opacity-100 transition-opacity flex flex-col items-center justify-center gap-3">
                        <div className="flex gap-2 font-bold">
                          <button onClick={() => movePhoto(i, -1)} disabled={i === 0} className="p-2 bg-white rounded-lg text-blue-600 disabled:opacity-30"><ArrowLeft size={18}/></button>
                          <button onClick={() => { setEditingImageIdx(i); setIsEditorOpen(true); }} className="p-2 bg-white rounded-lg text-slate-800"><Settings size={18}/></button>
                          <button onClick={() => movePhoto(i, 1)} disabled={i === formData.photos.length - 1} className="p-2 bg-white rounded-lg text-blue-600 disabled:opacity-30"><ArrowRight size={18}/></button>
                        </div>
                        <button onClick={() => setFormData(prev => ({ ...prev, photos: prev.photos.filter(item => item.id !== p.id) }))} className="p-2 bg-white rounded-lg text-red-500 shadow-lg font-bold"><Trash2 size={18}/></button>
                      </div>
                    </div>
                    <div className="space-y-4">
                      <div className="grid grid-cols-4 gap-1">
                        {photoCategories.map(cat => (
                          <button key={cat.value} onClick={() => setFormData(prev => ({ ...prev, photos: prev.photos.map(item => item.id === p.id ? { ...item, category: cat.value } : item) }))} className={`py-1.5 rounded-lg text-[9px] font-black ${p.category === cat.value ? `${cat.color} text-white shadow-sm` : 'bg-white text-slate-400 border'}`}>{cat.label.split(' ')[0]}</button>
                        ))}
                      </div>
                      <textarea value={p.description} onChange={e => setFormData(prev => ({ ...prev, photos: prev.photos.map(item => item.id === p.id ? { ...item, description: e.target.value } : item) }))} className="w-full bg-white border-2 rounded-xl p-3 text-xs h-24 outline-none focus:border-blue-500 font-bold font-sans" placeholder="현장 상황을 간략히 설명해 주세요." />
                    </div>
                  </div>
                ))}
              </div>
            </Section>

            <Section title="최종 보고서" icon={<ClipboardCheck className="text-indigo-500 w-6 h-6" />} action={<button onClick={() => runAIAssistant('final-analysis')} disabled={loading} className={STYLES.btnBlue}><Sparkles size={14}/> 종합 분석</button>} isLoading={loading}>
              <textarea rows={10} value={formData.finalConclusion} onChange={e => handleInputChange('finalConclusion', e.target.value)} className={`${STYLES.input} leading-relaxed italic text-lg h-64 font-serif font-bold`} />
            </Section>
          </>
        ) : (
          <div className="flex flex-col items-center gap-10 no-print">
             <button onClick={() => window.print()} className="px-10 py-5 bg-[#2d62ed] text-white rounded-full font-black shadow-2xl flex items-center gap-3 hover:scale-105 transition-all"><Printer /> 리포트 인쇄</button>
             <div className="bg-slate-400 p-[15mm] rounded-2xl shadow-inner max-h-[85vh] overflow-auto custom-scrollbar border-[10px] border-slate-500 font-bold">
               <PrintA4 data={formData} settings={settings} />
             </div>
          </div>
        )}
      </main>

      {/* --- 모달 영역 --- */}

      {/* 설정 모달 (위치 고정 해결) */}
      {isSettingsOpen && (
        <div className={STYLES.modalOverlay}>
          <div className="bg-white w-full max-w-4xl rounded-[3rem] shadow-2xl flex flex-col h-[780px] overflow-hidden font-bold">
            <div className="p-10 text-center flex flex-col items-center bg-slate-50 relative border-b">
              <button onClick={() => setIsSettingsOpen(false)} className="absolute top-10 right-10 p-2 text-slate-400 hover:text-slate-900 transition-colors font-bold"><X size={32}/></button>
              <div className="bg-blue-600 p-4 rounded-3xl mb-4 text-white shadow-xl shadow-blue-100 font-bold"><Settings size={40}/></div>
              <h3 className="text-3xl font-black uppercase tracking-tight italic font-sans font-bold">System Configuration</h3>
            </div>
            <div className="flex-1 px-14 py-10 overflow-y-auto grid grid-cols-2 gap-12 custom-scrollbar font-bold">
              <div className="space-y-8 font-bold font-sans">
                <Field label="회사명"><input value={settings.companyName} onChange={e => setSettings({...settings, companyName: e.target.value})} className={STYLES.input}/></Field>
                <Field label="회사 주소"><input value={settings.companyAddress} onChange={e => setSettings({...settings, companyAddress: e.target.value})} className={STYLES.input}/></Field>
                <div className="grid grid-cols-2 gap-4"><Field label="전화"><input value={settings.companyPhone} onChange={e => setSettings({...settings, companyPhone: e.target.value})} className={STYLES.input}/></Field><Field label="팩스"><input value={settings.companyFax} onChange={e => setSettings({...settings, companyFax: e.target.value})} className={STYLES.input}/></Field></div>
                <Field label="회사 CI 로고 (PNG 투명 지원)"><div className="h-24 bg-slate-50 rounded-2xl border-2 border-dashed flex items-center justify-center relative overflow-hidden group shadow-inner font-bold">{settings.companyLogo ? <img src={settings.companyLogo} className="h-full object-contain p-2 mix-blend-multiply" style={{ backgroundColor: 'transparent' }} /> : <ImageIcon size={32} className="text-slate-200 font-bold"/>}<label className="absolute inset-0 bg-black/50 opacity-0 group-hover:opacity-100 flex items-center justify-center cursor-pointer text-white text-[10px] font-bold">변경<input type="file" className="hidden font-bold" onChange={async e => setSettings({...settings, companyLogo: await optimizeImage(e.target.files[0], 400)})}/></label></div></Field>
                <Field label="Gemini API Key"><input type="password" value={settings.geminiKey} onChange={e => setSettings({...settings, geminiKey: e.target.value})} className={STYLES.input} placeholder="API 키를 입력하세요"/></Field>
              </div>
              <div className="space-y-8 font-bold font-sans">
                <div className="grid grid-cols-2 gap-4"><Field label="대표이사"><input value={settings.ceoName} onChange={e => setSettings({...settings, ceoName: e.target.value})} className={STYLES.input}/></Field><Field label="직함"><input value={settings.ceoTitle} onChange={e => setSettings({...settings, ceoTitle: e.target.value})} className={STYLES.input}/></Field></div>
                <div className="bg-slate-50 p-6 rounded-3xl border shadow-inner flex items-center gap-6"><div className="w-16 h-16 bg-white border rounded-xl flex items-center justify-center p-1 shadow-sm font-bold">{settings.ceoStamp && <img src={settings.ceoStamp} className="h-full object-contain mix-blend-multiply" style={{ backgroundColor: 'transparent' }} />}</div><input type="file" className="text-[10px] font-bold" onChange={async e => setSettings({...settings, ceoStamp: await optimizeImage(e.target.files[0], 200)})}/></div>
                <hr/>
                <div className="grid grid-cols-2 gap-4"><Field label="담당 엔지니어"><input value={settings.managerName} onChange={e => setSettings({...settings, managerName: e.target.value})} className={STYLES.input}/></Field><Field label="직함"><input value={settings.managerTitle} onChange={e => setSettings({...settings, managerTitle: e.target.value})} className={STYLES.input}/></Field></div>
                <div className="bg-slate-50 p-6 rounded-3xl border shadow-inner flex items-center gap-6"><div className="w-16 h-16 bg-white border rounded-xl flex items-center justify-center p-1 shadow-sm font-bold">{settings.managerStamp && <img src={settings.managerStamp} className="h-full object-contain mix-blend-multiply" style={{ backgroundColor: 'transparent' }} />}</div><input type="file" className="text-[10px] font-bold" onChange={async e => setSettings({...settings, managerStamp: await optimizeImage(e.target.files[0], 200)})}/></div>
                <div className="bg-blue-50 p-6 rounded-[2rem] border border-blue-100 font-bold">
                  <p className="text-[11px] font-black text-blue-600 mb-4 italic uppercase">리포트 하단 노출 설정</p>
                  <div className="flex gap-10">
                    <label className="flex items-center gap-3 cursor-pointer"><input type="radio" name="footerOpt" checked={settings.footerTarget === 'CEO'} onChange={() => setSettings({...settings, footerTarget: 'CEO'})} className="w-5 h-5 accent-blue-600 font-bold" /><span className="text-sm font-black text-slate-700">대표이사</span></label>
                    <label className="flex items-center gap-3 cursor-pointer"><input type="radio" name="footerOpt" checked={settings.footerTarget === 'MANAGER'} onChange={() => setSettings({...settings, footerTarget: 'MANAGER'})} className="w-5 h-5 accent-blue-600 font-bold" /><span className="text-sm font-black text-slate-700">담당자</span></label>
                  </div>
                </div>
              </div>
            </div>
            <div className="p-10 bg-slate-50 border-t"><button onClick={handleSaveSettings} className="w-full py-6 bg-slate-900 text-white rounded-[2rem] font-black shadow-xl hover:bg-black transition-all">설정 저장 및 닫기</button></div>
          </div>
        </div>
      )}

      {isAiReviewOpen && (
        <div className={STYLES.modalOverlay}>
          <div className="bg-white w-full max-w-5xl rounded-[3.5rem] shadow-2xl overflow-hidden flex flex-col h-[80vh] border font-bold animate-in fade-in duration-300">
            <div className="p-8 border-b flex items-center justify-between bg-slate-50 font-bold">
               <div className="flex items-center gap-4 font-black"><div className="bg-indigo-600 p-3 rounded-2xl text-white shadow-lg"><ArrowRightLeft size={28}/></div><h3 className="text-2xl text-slate-800">{aiReviewData.title}</h3></div>
               <button onClick={() => setIsAiReviewOpen(false)} className="p-2 font-bold"><X size={32}/></button>
            </div>
            <div className="flex-1 flex overflow-hidden">
               <div className="flex-1 p-10 border-r flex flex-col font-bold"><span className="text-[10px] text-slate-400 font-black uppercase mb-4">Original</span><div className="flex-1 bg-slate-50 rounded-[2rem] p-8 text-slate-500 overflow-y-auto italic whitespace-pre-wrap leading-relaxed font-bold">{aiReviewData.original}</div></div>
               <div className="flex-1 p-10 flex flex-col bg-indigo-50/20 font-bold font-sans"><span className="text-[10px] text-indigo-600 font-black uppercase mb-4 font-bold">Refined Proposal</span><div className="flex-1 bg-white border-2 border-indigo-100 rounded-[2rem] p-8 text-slate-800 overflow-y-auto leading-[1.9] shadow-xl whitespace-pre-wrap font-bold">{aiReviewData.suggested}</div></div>
            </div>
            <div className="p-8 bg-slate-50 border-t flex justify-end gap-5 font-black">
              <button onClick={() => setIsAiReviewOpen(false)} className="px-10 py-5 bg-white border rounded-[1.5rem] font-bold">취소</button>
              <button onClick={() => { handleInputChange(aiReviewData.field, aiReviewData.suggested); setIsAiReviewOpen(false); }} className="px-14 py-5 bg-indigo-600 text-white rounded-[1.5rem] shadow-xl hover:bg-indigo-700 transition-all font-bold">적용하기</button>
            </div>
          </div>
        </div>
      )}

      {isSaveAsModalOpen && (
        <div className={STYLES.modalOverlay}>
          <div className="bg-white w-full max-w-md rounded-[3rem] shadow-2xl p-12 text-center space-y-8 font-bold font-sans animate-in zoom-in-95">
            <div className="bg-[#2d62ed] w-20 h-20 rounded-[2rem] flex items-center justify-center text-white mx-auto shadow-xl"><HardDrive size={40}/></div>
            <h3 className="text-2xl font-black uppercase italic">Save Report File</h3>
            <div className="text-left"><Field label="파일명"><div className="relative font-bold"><input value={saveFileName} onChange={e => setSaveFileName(e.target.value)} className={STYLES.input}/><span className="absolute right-6 top-1/2 -translate-y-1/2 text-slate-300 font-mono font-bold">.json</span></div></Field></div>
            <div className="flex gap-4 font-black font-bold"><button onClick={() => setIsSaveAsModalOpen(false)} className="flex-1 py-5 bg-slate-100 rounded-2xl">취소</button><button onClick={handleSaveAs} className="flex-1 py-5 bg-[#2d62ed] text-white rounded-2xl shadow-lg font-bold">저장 위치 선택</button></div>
          </div>
        </div>
      )}

      {/* 이미지 정밀 에디터 */}
      {isEditorOpen && editingImageIdx !== null && (
        <div className="fixed inset-0 z-[12000] bg-black/95 backdrop-blur-xl flex items-center justify-center p-6">
          <div className="bg-white w-full max-w-5xl rounded-[3.5rem] overflow-hidden shadow-2xl flex h-[85vh] font-bold animate-in fade-in duration-300">
            <div className="flex-1 bg-slate-900 relative flex items-center justify-center p-10 overflow-hidden">
                <img src={formData.photos[editingImageIdx].url} className="max-h-full object-contain shadow-2xl font-bold" style={{ transform: `rotate(${formData.photos[editingImageIdx].settings.rotate}deg) scale(${formData.photos[editingImageIdx].settings.zoom}) translate(${formData.photos[editingImageIdx].settings.x}px, ${formData.photos[editingImageIdx].settings.y}px)`, filter: `brightness(${formData.photos[editingImageIdx].settings.brightness}%) contrast(${formData.photos[editingImageIdx].settings.contrast}%)` }} />
                <button onClick={() => setIsEditorOpen(false)} className="absolute top-10 right-10 p-4 bg-white/10 rounded-full text-white font-bold"><X size={28}/></button>
            </div>
            <div className="w-80 p-10 bg-white flex flex-col justify-between font-black font-sans">
              <div className="space-y-8">
                <h3 className="text-2xl font-black uppercase italic border-b pb-4">Precision Fix</h3>
                <div className="space-y-6">
                  <label className="text-[10px] text-slate-400 block font-bold">ZOOM</label>
                  <input type="range" min="0.5" max="2.5" step="0.1" value={formData.photos[editingImageIdx].settings.zoom} onChange={e => setFormData({...formData, photos: formData.photos.map((pt, i) => i === editingImageIdx ? {...pt, settings: {...pt.settings, zoom: parseFloat(e.target.value)}} : pt)})} className="w-full accent-blue-600 font-bold"/>
                  <label className="text-[10px] text-slate-400 block font-bold font-bold font-bold font-bold font-bold font-bold font-bold font-bold font-bold font-bold">BRIGHTNESS</label>
                  <input type="range" min="50" max="150" value={formData.photos[editingImageIdx].settings.brightness} onChange={e => setFormData({...formData, photos: formData.photos.map((pt, i) => i === editingImageIdx ? {...pt, settings: {...pt.settings, brightness: parseInt(e.target.value)}} : pt)})} className="w-full accent-blue-600 font-bold"/>
                </div>
              </div>
              <button onClick={() => setIsEditorOpen(false)} className="w-full py-6 bg-blue-600 text-white rounded-[2rem] shadow-xl font-bold">편집 완료</button>
            </div>
          </div>
        </div>
      )}
    </div>
  );
}

// --- 인쇄물 생성 컴포넌트 ---
function PrintA4({ data, settings }) {
  const targetStamp = settings.footerTarget === 'CEO' ? settings.ceoStamp : settings.managerStamp;
  const targetName = settings.footerTarget === 'CEO' ? `${settings.ceoName} ${settings.ceoTitle}` : `${settings.managerName} ${settings.managerTitle}`;
  
  return (
    <div className="bg-white font-sans mx-auto p-[15mm] relative shadow-sm font-bold text-slate-900 text-left" style={{ width: '210mm', minHeight: '297mm' }}>
      
      {/* 0. 헤더 섹션 (로고 및 문서 번호) */}
      <div className="flex justify-between items-start border-b-4 border-slate-900 pb-4 mb-8">
        <div className="flex items-center gap-3">
          <div className="h-14 flex items-center font-bold">
            {settings.companyLogo ? 
              <img src={settings.companyLogo} className="h-full object-contain mix-blend-multiply" style={{ backgroundColor: 'transparent', display: 'block' }} /> : 
              <div className="w-10 h-10 bg-blue-600 rounded-lg flex items-center justify-center text-white font-black font-sans font-bold">IS</div>}
          </div>
          <h1 className="text-3xl font-black tracking-tighter uppercase italic leading-none font-sans font-bold">Work Completion Report</h1>
        </div>
        <div className="text-right">
          <p className="text-[9px] font-bold text-slate-400 uppercase tracking-widest leading-none font-sans font-bold">Document Ref.</p>
          <p className="text-[11px] font-black font-mono whitespace-nowrap mt-1 uppercase font-bold">{data.docNo}</p>
        </div>
      </div>

      <div className="text-center py-8 mb-6 bg-slate-50 border border-slate-200">
        <h2 className="text-2xl font-black mb-2 font-sans font-bold">{data.project || 'PROJECT NAME'}</h2>
        <p className="text-slate-500 text-[10px] tracking-[0.5em] uppercase font-bold font-sans">최종 세정 결과 보고서</p>
      </div>

      {/* 정보 요약 표 */}
      <table className="w-full border-collapse mb-10 text-[11px] text-left font-bold border-t-2 border-slate-900 font-sans">
        <tbody>
          <tr className="border-b border-slate-200 font-bold">
            <th className="w-32 bg-slate-100 p-3 font-black">CLIENT</th>
            <td className="p-3 border-r border-slate-200 font-bold">{data.client || "-"}</td>
            <th className="w-32 bg-slate-100 p-3 font-black">CLIENT CONTACT</th>
            <td className="p-3 font-bold">{data.clientContact || "-"}</td>
          </tr>
          <tr className="border-b border-slate-200 font-bold">
            <th className="bg-slate-100 p-3 font-black">EQUIPMENT</th>
            <td className="p-3 border-r border-slate-200 font-bold">{data.equipmentName || "-"}</td>
            <th className="bg-slate-100 p-3 font-black">DATE</th>
            <td className="p-3 font-bold">{data.date || "-"}</td>
          </tr>
          <tr>
            <th className="bg-slate-100 p-3 font-black">EQUIPMENT SPEC</th>
            <td colSpan="3" className="p-3 font-bold">{data.equipmentSpec || "-"}</td>
          </tr>
        </tbody>
      </table>

      {/* 1. Chemical Specifications (요청 순서 1) */}
      <div className="mb-10 page-break-avoid font-sans font-bold">
        <h3 className={STYLES.printH2}>1. Chemical Specifications</h3>
        <table className="w-full text-[10px] border-collapse font-bold">
          <thead className="bg-slate-800 text-white font-black font-sans font-bold">
            <tr>
              <th className="p-2 border border-slate-800 w-40 text-left px-4 font-bold">PRODUCT NAME</th>
              <th className="p-2 border border-slate-800 w-28 text-center px-4 font-bold">AMOUNT</th>
              <th className="p-2 border border-slate-800 text-left px-4 font-bold">SPECIFICATIONS / NOTE</th>
            </tr>
          </thead>
          <tbody>
            {data.chemicals.map(c => (
              <tr key={c.id} className="border-b border-slate-200">
                <td className="p-2.5 font-black px-4">{c.name || "-"}</td>
                <td className="p-2.5 text-center font-bold">{c.amount || "-"}</td>
                <td className="p-2.5 px-4 text-slate-600 italic font-medium">{c.desc || "-"}</td>
              </tr>
            ))}
          </tbody>
        </table>
      </div>

      {/* 2. Operation Work Schedule (요청 순서 2) */}
      <div className="mb-10 page-break-avoid font-sans font-bold font-bold font-bold font-bold font-bold font-bold font-bold font-bold">
        <h3 className={STYLES.printH2}>2. Operation Work Schedule</h3>
        <table className="w-full text-[10px] border-collapse font-bold font-sans">
          <thead className="bg-slate-900 text-white font-black font-sans font-bold">
            <tr>
              <th className="p-2 border border-slate-900 w-24">DATE</th>
              <th className="p-2 border border-slate-900 w-24 text-center">TIME</th>
              <th className="p-2 border border-slate-900 w-32 text-center">CATEGORY</th>
              <th className="p-2 border border-slate-900 text-left px-4 font-sans font-bold">CONTENT</th>
            </tr>
          </thead>
          <tbody>
            {data.schedule.map(s => (
              <tr key={s.id} className="border-b border-slate-200 font-sans font-bold">
                <td className="p-2 text-center font-bold text-slate-600">{s.date}</td>
                <td className="p-2 text-center font-bold text-slate-600">{s.time}</td>
                <td className="p-2 text-center font-black text-slate-900 uppercase">{s.category}</td>
                <td className="p-2 px-4 font-bold text-slate-800 text-left">{s.content}</td>
              </tr>
            ))}
          </tbody>
        </table>
      </div>

      {/* 3. Project Summary (요청 순서 3) */}
      <div className="mb-12 font-sans font-bold">
        <h3 className={STYLES.printH2}>3. Project Summary</h3>
        <div className="p-8 bg-slate-50 border rounded-2xl text-[12px] font-bold leading-[1.9] whitespace-pre-wrap italic border-slate-200 shadow-inner font-sans font-bold font-bold font-bold">
          {data.overview || "사업 요약 데이터가 없습니다."}
        </div>
      </div>

      {/* 4. Photographic Evidence Archive */}
      <div className="mb-12 font-bold font-sans">
        <h3 className={STYLES.printH2}>4. Photographic Evidence Archive</h3>
        <div className="grid grid-cols-2 gap-6 font-bold font-bold font-bold">
          {data.photos.map(p => (
            <div key={p.id} className="space-y-3 break-inside-avoid border border-slate-100 p-3 bg-slate-50/50 rounded-xl font-bold font-sans shadow-sm">
              <div className="aspect-[4/3] border overflow-hidden rounded-lg bg-white font-bold">
                <img src={p.url} className="w-full h-full object-cover font-bold" style={{ transform: `rotate(${p.settings.rotate}deg) scale(${p.settings.zoom}) translate(${p.settings.x}px, ${p.settings.y}px)`, filter: `brightness(${p.settings.brightness}%)` }} />
              </div>
              <div className="px-1 font-bold font-bold font-bold">
                <p className="text-[10px] font-black text-blue-600 uppercase mb-1 font-sans">[{p.category}]</p>
                <p className="text-[11px] leading-tight text-slate-700 font-black font-bold font-sans">{p.description || "-"}</p>
              </div>
            </div>
          ))}
        </div>
      </div>

      {/* 5. Technical Conclusion */}
      <div className="mb-20 font-bold font-sans">
        <h3 className={STYLES.printH2}>5. Technical Conclusion</h3>
        <div className="p-8 border-2 border-slate-200 rounded-3xl text-[12.5px] leading-[1.8] whitespace-pre-wrap font-black italic shadow-inner bg-white font-sans">
          {data.finalConclusion || "분석 결론 데이터가 존재하지 않습니다."}
        </div>
      </div>

      {/* 푸터 및 서명 */}
      <div className="mt-auto pt-16 border-t-2 border-slate-100 flex justify-between items-center relative font-sans font-bold">
        <div className="text-[10px] text-slate-400 font-bold space-y-1 text-left font-bold font-bold font-bold">
          <p>{settings.companyAddress}</p>
          <p>TEL: {settings.companyPhone} | FAX: {settings.companyFax}</p>
        </div>
        <div className="text-center relative font-bold font-bold font-bold font-bold">
          <div className="w-64 border-b-2 border-slate-900 mb-2 font-bold font-bold"></div>
          <p className="text-xs font-black text-slate-900 font-bold font-bold uppercase">{settings.companyName} {targetName} (인)</p>
          {targetStamp && (
            <img src={targetStamp} className="absolute -top-12 right-6 w-24 h-24 object-contain mix-blend-multiply" style={{ backgroundColor: 'transparent', display: 'block' }} />
          )}
        </div>
      </div>
    </div>
  );
}