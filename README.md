# Youtube
import React, { useState, useEffect } from 'react';
import { 
  LayoutDashboard, 
  Search, 
  BarChart2, 
  AlertCircle, 
  CheckCircle, 
  Youtube, 
  TrendingUp, 
  Users, 
  Eye, 
  MessageSquare, 
  ThumbsUp,
  Copy,
  ArrowRight,
  Settings,
  LogOut,
  Loader2,
  ShieldCheck
} from 'lucide-react';

// --- Bileşenler ---

const Card = ({ children, className = "" }) => (
  <div className={`bg-white rounded-xl shadow-sm border border-gray-100 p-6 ${className}`}>
    {children}
  </div>
);

const Button = ({ children, onClick, variant = "primary", className = "", disabled = false }) => {
  const variants = {
    primary: "bg-red-600 hover:bg-red-700 text-white shadow-md shadow-red-200 disabled:opacity-50 disabled:cursor-not-allowed",
    secondary: "bg-gray-100 hover:bg-gray-200 text-gray-800",
    outline: "border-2 border-gray-200 hover:border-gray-300 text-gray-600",
    ghost: "hover:bg-gray-100 text-gray-600"
  };
  return (
    <button 
      onClick={onClick}
      disabled={disabled}
      className={`px-4 py-2 rounded-lg font-medium transition-all duration-200 flex items-center justify-center gap-2 ${variants[variant]} ${className}`}
    >
      {children}
    </button>
  );
};

const Badge = ({ children, color = "gray" }) => {
  const colors = {
    green: "bg-green-100 text-green-700",
    red: "bg-red-100 text-red-700",
    yellow: "bg-yellow-100 text-yellow-800",
    gray: "bg-gray-100 text-gray-600"
  };
  return (
    <span className={`px-2.5 py-0.5 rounded-full text-xs font-semibold ${colors[color]}`}>
      {children}
    </span>
  );
};

// --- Ana Uygulama ---

export default function App() {
  // Authentication State
  const [isAuthenticated, setIsAuthenticated] = useState(false);
  const [isLoading, setIsLoading] = useState(false);
  const [userChannel, setUserChannel] = useState(null);

  const [activeTab, setActiveTab] = useState('dashboard');
  
  // State - Video Denetimi
  const [auditData, setAuditData] = useState({
    title: '',
    description: '',
    tags: ''
  });
  const [auditResult, setAuditResult] = useState(null);

  // State - Anahtar Kelime
  const [keywordInput, setKeywordInput] = useState('');
  const [keywordResults, setKeywordResults] = useState([]);

  // --- Simüle Edilmiş Giriş Fonksiyonu ---
  const handleLogin = () => {
    setIsLoading(true);
    // Gerçek uygulamada burada Google OAuth penceresi açılır
    setTimeout(() => {
      setUserChannel({
        name: "Yazılım Günlükleri",
        avatar: "https://api.dicebear.com/7.x/avataaars/svg?seed=Felix",
        subscribers: "12.4K",
        views: "458.2K"
      });
      setIsAuthenticated(true);
      setIsLoading(false);
    }, 2000); // 2 saniye bekleme simülasyonu
  };

  const handleLogout = () => {
    setIsAuthenticated(false);
    setUserChannel(null);
    setActiveTab('dashboard');
  };

  // Video Analiz Mantığı
  const analyzeVideo = () => {
    const titleLength = auditData.title.length;
    const descLength = auditData.description.length;
    const tagCount = auditData.tags.split(',').filter(t => t.trim() !== '').length;
    
    let score = 0;
    let suggestions = [];

    if (titleLength >= 40 && titleLength <= 60) score += 30;
    else suggestions.push("Başlık uzunluğu 40-60 karakter arasında olmalı (Şu an: " + titleLength + ").");

    if (descLength > 200) {
      score += 30;
      if (auditData.description.includes(auditData.title)) score += 10;
      else suggestions.push("Video başlığı açıklamanın ilk cümlesinde geçmiyor.");
    } else {
      suggestions.push("Açıklama çok kısa. En az 200 karakter yazmalısın.");
    }

    if (tagCount >= 5 && tagCount <= 15) score += 30;
    else suggestions.push("Etiket sayısı 5 ile 15 arasında olmalı.");

    setAuditResult({ score, suggestions });
  };

  // Anahtar Kelime Simülasyonu
  const searchKeywords = () => {
    if (!keywordInput) return;
    const mockResults = [
      { text: keywordInput, volume: 85, competition: 90 },
      { text: `${keywordInput} nasıl yapılır`, volume: 65, competition: 40 },
      { text: `${keywordInput} inceleme`, volume: 45, competition: 30 },
      { text: `en iyi ${keywordInput}`, volume: 55, competition: 75 },
      { text: `${keywordInput} 2024`, volume: 30, competition: 20 },
    ];
    setKeywordResults(mockResults);
  };

  // --- Login Ekranı ---
  if (!isAuthenticated) {
    return (
      <div className="min-h-screen bg-slate-50 flex items-center justify-center p-4">
        <div className="max-w-md w-full bg-white rounded-2xl shadow-xl p-8 text-center">
          <div className="w-20 h-20 bg-red-100 rounded-full flex items-center justify-center mx-auto mb-6">
            <Youtube size={40} className="text-red-600" />
          </div>
          <h1 className="text-2xl font-bold text-gray-900 mb-2">Creator Pro'ya Hoş Geldiniz</h1>
          <p className="text-gray-500 mb-8">Kanal analitiğinizi yönetmek ve yapay zeka destekli öneriler almak için YouTube hesabınızı bağlayın.</p>
          
          <div className="space-y-4">
            <Button 
              onClick={handleLogin} 
              className="w-full py-3 text-lg"
              disabled={isLoading}
            >
              {isLoading ? (
                <>
                  <Loader2 className="animate-spin" /> Bağlanıyor...
                </>
              ) : (
                <>
                  <Youtube size={20} /> YouTube ile Giriş Yap
                </>
              )}
            </Button>
            
            <p className="text-xs text-gray-400 flex items-center justify-center gap-1 mt-4">
              <ShieldCheck size={12} />
              Google onaylı güvenli bağlantı
            </p>
          </div>

          <div className="mt-8 pt-6 border-t border-gray-100">
            <div className="flex justify-center gap-6 text-sm text-gray-500">
              <div className="flex flex-col items-center">
                <span className="font-bold text-gray-900">10K+</span>
                <span>Kullanıcı</span>
              </div>
              <div className="flex flex-col items-center">
                <span className="font-bold text-gray-900">5M+</span>
                <span>Analiz</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    );
  }

  // --- Ana Dashboard İçeriği ---
  const renderContent = () => {
    switch (activeTab) {
      case 'dashboard':
        return (
          <div className="space-y-6 animate-fadeIn">
            {/* Karşılama Banner */}
            <div className="bg-gradient-to-r from-slate-900 to-slate-800 rounded-xl p-8 text-white flex justify-between items-center">
              <div>
                <h2 className="text-2xl font-bold mb-2">Merhaba, {userChannel.name}! 👋</h2>
                <p className="text-slate-300">Kanalın bu hafta harika gidiyor. İzlenmelerin %12 arttı.</p>
              </div>
              <div className="hidden md:block bg-white/10 p-4 rounded-lg backdrop-blur-sm">
                <p className="text-xs text-slate-300 mb-1">Canlı Abone Sayısı</p>
                <p className="text-3xl font-mono font-bold">{userChannel.subscribers}</p>
              </div>
            </div>

            <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
              <Card className="border-l-4 border-l-red-500">
                <div className="flex justify-between items-start">
                  <div>
                    <p className="text-gray-500 text-sm mb-1">Toplam İzlenme</p>
                    <h3 className="text-2xl font-bold text-gray-800">{userChannel.views}</h3>
                  </div>
                  <Eye className="text-red-100 bg-red-50 p-2 rounded-lg w-10 h-10" />
                </div>
              </Card>
              
              <Card className="border-l-4 border-l-blue-500">
                <div className="flex justify-between items-start">
                  <div>
                    <p className="text-gray-500 text-sm mb-1">30 Günlük Gelir</p>
                    <h3 className="text-2xl font-bold text-gray-800">₺4,250</h3>
                  </div>
                  <TrendingUp className="text-blue-100 bg-blue-50 p-2 rounded-lg w-10 h-10" />
                </div>
              </Card>

              <Card className="border-l-4 border-l-green-500">
                <div className="flex justify-between items-start">
                  <div>
                    <p className="text-gray-500 text-sm mb-1">Ort. Görüntüleme Süresi</p>
                    <h3 className="text-2xl font-bold text-gray-800">4:12</h3>
                  </div>
                  <Users className="text-green-100 bg-green-50 p-2 rounded-lg w-10 h-10" />
                </div>
              </Card>
            </div>

            <div className="grid grid-cols-1 lg:grid-cols-2 gap-6">
              <Card>
                <h3 className="font-bold text-lg mb-4 flex items-center gap-2">
                  <AlertCircle size={20} className="text-red-500" />
                  Acil Aksiyonlar
                </h3>
                <ul className="space-y-3">
                  <li className="flex items-start gap-3 p-3 bg-red-50 rounded-lg border border-red-100">
                    <div className="mt-1"><MessageSquare size={16} className="text-red-600" /></div>
                    <div>
                      <p className="font-medium text-red-900">Yanıtlanmamış Yorumlar</p>
                      <p className="text-sm text-red-700">Son videona gelen 12 yeni yoruma henüz yanıt vermedin.</p>
                      <button className="text-xs font-bold text-red-600 mt-2 hover:underline">Yorumları Yönet</button>
                    </div>
                  </li>
                </ul>
              </Card>

              <Card>
                <h3 className="font-bold text-lg mb-4 flex items-center gap-2">
                  <TrendingUp size={20} className="text-blue-500" />
                  Kategori Trendleri
                </h3>
                <div className="space-y-3">
                  {['Yapay Zeka', 'React 19', 'Yazılımcı Maaşları'].map((trend, i) => (
                    <div key={i} className="flex items-center justify-between p-3 hover:bg-gray-50 rounded-lg cursor-pointer border border-gray-100">
                      <span className="font-medium text-gray-700">#{i+1} {trend}</span>
                      <Badge color="green">Yükselişte</Badge>
                    </div>
                  ))}
                </div>
              </Card>
            </div>
          </div>
        );

      case 'keywords':
        return (
          <div className="space-y-6 animate-fadeIn">
            <Card>
              <h2 className="text-xl font-bold mb-4">Anahtar Kelime Planlayıcı</h2>
              <div className="flex gap-2">
                <div className="relative flex-1">
                  <Search className="absolute left-3 top-3 text-gray-400" size={20} />
                  <input 
                    type="text" 
                    placeholder="Örn: Fitness, Yemek Tarifi, Python..." 
                    className="w-full pl-10 pr-4 py-2.5 border border-gray-200 rounded-lg focus:ring-2 focus:ring-red-500 focus:outline-none"
                    value={keywordInput}
                    onChange={(e) => setKeywordInput(e.target.value)}
                    onKeyDown={(e) => e.key === 'Enter' && searchKeywords()}
                  />
                </div>
                <Button onClick={searchKeywords}>Analiz Et</Button>
              </div>
            </Card>

            {keywordResults.length > 0 && (
              <div className="bg-white rounded-xl shadow-sm border border-gray-100 overflow-hidden">
                <table className="w-full text-left">
                  <thead className="bg-gray-50">
                    <tr>
                      <th className="p-4 font-semibold text-gray-600">Anahtar Kelime</th>
                      <th className="p-4 font-semibold text-gray-600">Hacim (Aylık)</th>
                      <th className="p-4 font-semibold text-gray-600">Rekabet</th>
                      <th className="p-4 font-semibold text-gray-600">Puan</th>
                    </tr>
                  </thead>
                  <tbody className="divide-y divide-gray-100">
                    {keywordResults.map((kw, idx) => (
                      <tr key={idx} className="hover:bg-gray-50">
                        <td className="p-4 font-medium text-gray-800">{kw.text}</td>
                        <td className="p-4">
                          <div className="flex items-center gap-2">
                            <div className="w-24 h-2 bg-gray-200 rounded-full overflow-hidden">
                              <div className="h-full bg-blue-500" style={{ width: `${kw.volume}%` }}></div>
                            </div>
                            <span className="text-xs text-gray-500">{kw.volume * 100}+</span>
                          </div>
                        </td>
                        <td className="p-4">
                          <Badge color={kw.competition > 70 ? 'red' : kw.competition > 40 ? 'yellow' : 'green'}>
                            {kw.competition > 70 ? 'Yüksek' : kw.competition > 40 ? 'Orta' : 'Düşük'}
                          </Badge>
                        </td>
                        <td className="p-4 font-bold text-gray-700">
                          {100 - kw.competition + (kw.volume/5)}
                        </td>
                      </tr>
                    ))}
                  </tbody>
                </table>
              </div>
            )}
          </div>
        );

      case 'audit':
        return (
          <div className="space-y-6 animate-fadeIn">
             <div className="grid grid-cols-1 lg:grid-cols-3 gap-6">
              <div className="lg:col-span-2 space-y-6">
                <Card>
                  <h2 className="text-xl font-bold mb-4 flex items-center gap-2">
                    <Youtube className="text-red-600" />
                    Video Optimizasyon Aracı
                  </h2>
                  
                  <div className="space-y-4">
                    <div>
                      <label className="block text-sm font-medium text-gray-700 mb-1">Video Başlığı</label>
                      <div className="relative">
                        <input 
                          type="text" 
                          className="w-full p-3 border border-gray-200 rounded-lg focus:ring-2 focus:ring-red-500 outline-none"
                          placeholder="Videonun başlığını buraya yapıştır..."
                          value={auditData.title}
                          onChange={(e) => setAuditData({...auditData, title: e.target.value})}
                        />
                        <span className={`absolute right-3 top-3 text-xs font-medium ${auditData.title.length > 60 ? 'text-red-500' : 'text-gray-400'}`}>
                          {auditData.title.length}/60
                        </span>
                      </div>
                    </div>

                    <div>
                      <label className="block text-sm font-medium text-gray-700 mb-1">Açıklama</label>
                      <textarea 
                        className="w-full p-3 border border-gray-200 rounded-lg focus:ring-2 focus:ring-red-500 outline-none h-32"
                        placeholder="Video açıklamasını buraya yapıştır..."
                        value={auditData.description}
                        onChange={(e) => setAuditData({...auditData, description: e.target.value})}
                      />
                    </div>

                    <div>
                      <label className="block text-sm font-medium text-gray-700 mb-1">Etiketler (Virgülle ayır)</label>
                      <input 
                        type="text" 
                        className="w-full p-3 border border-gray-200 rounded-lg focus:ring-2 focus:ring-red-500 outline-none"
                        placeholder="oyun, minecraft, eğlence..."
                        value={auditData.tags}
                        onChange={(e) => setAuditData({...auditData, tags: e.target.value})}
                      />
                    </div>

                    <Button onClick={analyzeVideo} className="w-full py-3">
                      SEO Analizi Yap
                    </Button>
                  </div>
                </Card>
              </div>

              <div className="lg:col-span-1">
                {auditResult ? (
                  <div className="space-y-4">
                     <Card className="text-center border-t-4 border-t-red-500">
                        <p className="text-gray-500 font-medium mb-2">SEO Skoru</p>
                        <div className="text-5xl font-black text-gray-800 mb-2">
                          {auditResult.score}<span className="text-2xl text-gray-400">/100</span>
                        </div>
                        <div className="w-full bg-gray-200 rounded-full h-2 mb-4">
                          <div 
                            className={`h-2 rounded-full ${auditResult.score > 80 ? 'bg-green-500' : auditResult.score > 50 ? 'bg-yellow-500' : 'bg-red-500'}`}
                            style={{width: `${auditResult.score}%`}}
                          ></div>
                        </div>
                     </Card>

                     <Card>
                       <h3 className="font-bold mb-3">Eksik Taraflar</h3>
                       {auditResult.suggestions.length === 0 ? (
                         <div className="text-green-600 flex items-center gap-2">
                           <CheckCircle size={20} /> Harika! Her şey mükemmel görünüyor.
                         </div>
                       ) : (
                         <ul className="space-y-3">
                           {auditResult.suggestions.map((sug, i) => (
                             <li key={i} className="flex items-start gap-2 text-sm text-gray-700">
                               <AlertCircle size={16} className="text-red-500 min-w-[16px] mt-0.5" />
                               {sug}
                             </li>
                           ))}
                         </ul>
                       )}
                     </Card>
                  </div>
                ) : (
                  <div className="h-full flex flex-col items-center justify-center text-gray-400 border-2 border-dashed border-gray-200 rounded-xl p-6 bg-gray-50">
                    <Search size={48} className="mb-4 opacity-20" />
                    <p className="text-center text-sm">Analiz için soldaki formu doldur ve butona bas.</p>
                  </div>
                )}
              </div>
             </div>
          </div>
        );

      case 'competitors':
        return (
          <div className="space-y-6 animate-fadeIn">
            <Card>
              <div className="flex justify-between items-center mb-6">
                <h2 className="text-xl font-bold">Rakip Takibi</h2>
                <Button variant="outline" className="text-sm">+ Rakip Ekle</Button>
              </div>
              
              <div className="overflow-x-auto">
                <table className="w-full">
                  <thead className="bg-gray-50 border-b border-gray-200">
                    <tr>
                      <th className="text-left p-4 text-gray-500 font-medium text-sm">Kanal Adı</th>
                      <th className="text-left p-4 text-gray-500 font-medium text-sm">Abone</th>
                      <th className="text-left p-4 text-gray-500 font-medium text-sm">Günlük İzlenme</th>
                      <th className="text-left p-4 text-gray-500 font-medium text-sm">Yükleme Sıklığı</th>
                      <th className="text-left p-4 text-gray-500 font-medium text-sm">Durum</th>
                    </tr>
                  </thead>
                  <tbody className="divide-y divide-gray-100">
                    {[
                      { name: 'TechMaster TR', subs: '45.2K', views: '12K', freq: 'Günlük', status: 'up' },
                      { name: 'Yazılım Günlüğü', subs: '12.8K', views: '3.5K', freq: 'Haftalık', status: 'down' },
                      { name: 'Kod Dünyası', subs: '89.1K', views: '25K', freq: '3 Günde Bir', status: 'up' }
                    ].map((comp, i) => (
                      <tr key={i} className="hover:bg-gray-50">
                        <td className="p-4 flex items-center gap-3">
                          <div className="w-8 h-8 rounded-full bg-gray-200 flex items-center justify-center font-bold text-gray-500">
                            {comp.name[0]}
                          </div>
                          <span className="font-medium text-gray-800">{comp.name}</span>
                        </td>
                        <td className="p-4 text-gray-600">{comp.subs}</td>
                        <td className="p-4 text-gray-600">{comp.views}</td>
                        <td className="p-4 text-gray-600">{comp.freq}</td>
                        <td className="p-4">
                          {comp.status === 'up' ? (
                            <Badge color="green">Büyüyor</Badge>
                          ) : (
                            <Badge color="red">Düşüşte</Badge>
                          )}
                        </td>
                      </tr>
                    ))}
                  </tbody>
                </table>
              </div>
            </Card>

            <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
              <Card className="bg-blue-50 border-blue-100">
                <h3 className="font-bold text-blue-900 mb-2">Rakiplerden Ne Öğrendik?</h3>
                <p className="text-sm text-blue-800 mb-4">
                  "Kod Dünyası" kanalı kısa (Shorts) içeriklere ağırlık vererek son ayda %20 büyüme yakaladı.
                </p>
                <Button variant="outline" className="bg-white border-blue-200 text-blue-700 hover:bg-blue-100 w-full text-sm">
                  Detaylı Raporu Gör
                </Button>
              </Card>
              <Card className="bg-orange-50 border-orange-100">
                <h3 className="font-bold text-orange-900 mb-2">Fırsat Alarmı</h3>
                <p className="text-sm text-orange-800 mb-4">
                  Rakiplerinizin hiçbiri henüz "React 19 Yenilikleri" hakkında video çekmedi. Bu konu boşlukta!
                </p>
                <Button variant="outline" className="bg-white border-orange-200 text-orange-700 hover:bg-orange-100 w-full text-sm">
                  Video Fikri Oluştur
                </Button>
              </Card>
            </div>
          </div>
        );

      case 'settings':
        return (
           <div className="space-y-6 animate-fadeIn">
             <Card>
               <h2 className="text-xl font-bold mb-6">Ayarlar</h2>
               <div className="flex items-center gap-4 p-4 border border-gray-200 rounded-lg">
                 <img src={userChannel.avatar} alt="Avatar" className="w-16 h-16 rounded-full" />
                 <div className="flex-1">
                   <h3 className="font-bold text-lg">{userChannel.name}</h3>
                   <p className="text-gray-500 text-sm">Bağlı YouTube Kanalı</p>
                 </div>
                 <Button variant="outline" onClick={handleLogout} className="text-red-600 border-red-200 hover:bg-red-50">
                   <LogOut size={18} /> Çıkış Yap
                 </Button>
               </div>
               
               <div className="mt-6 space-y-4">
                 <div className="flex items-center justify-between p-3 hover:bg-gray-50 rounded">
                    <div>
                      <p className="font-medium">API Bağlantısı</p>
                      <p className="text-xs text-gray-500">Veri yenileme sıklığı</p>
                    </div>
                    <Badge color="green">Aktif</Badge>
                 </div>
                 <div className="flex items-center justify-between p-3 hover:bg-gray-50 rounded">
                    <div>
                      <p className="font-medium">Bildirimler</p>
                      <p className="text-xs text-gray-500">Masaüstü bildirimleri</p>
                    </div>
                    <div className="w-10 h-6 bg-red-600 rounded-full relative cursor-pointer">
                      <div className="absolute right-1 top-1 w-4 h-4 bg-white rounded-full"></div>
                    </div>
                 </div>
               </div>
             </Card>
           </div>
        );

      default:
        return <div>Sayfa bulunamadı.</div>;
    }
  };

  return (
    <div className="min-h-screen bg-slate-50 text-gray-800 font-sans flex flex-col md:flex-row">
      {/* Sidebar */}
      <aside className="w-full md:w-64 bg-white border-r border-gray-200 flex-shrink-0 z-10">
        <div className="p-6 flex items-center gap-3 border-b border-gray-100">
          <div className="bg-red-600 p-2 rounded-lg text-white">
            <Youtube size={24} />
          </div>
          <div>
            <h1 className="font-bold text-lg tracking-tight">Creator Pro</h1>
            <p className="text-xs text-gray-500">Otomasyon Aracı</p>
          </div>
        </div>
        
        <nav className="p-4 space-y-1">
          <button 
            onClick={() => setActiveTab('dashboard')}
            className={`w-full flex items-center gap-3 px-4 py-3 rounded-lg text-sm font-medium transition-colors ${activeTab === 'dashboard' ? 'bg-red-50 text-red-600' : 'text-gray-600 hover:bg-gray-50'}`}
          >
            <LayoutDashboard size={18} />
            Gösterge Paneli
          </button>
          <button 
            onClick={() => setActiveTab('keywords')}
            className={`w-full flex items-center gap-3 px-4 py-3 rounded-lg text-sm font-medium transition-colors ${activeTab === 'keywords' ? 'bg-red-50 text-red-600' : 'text-gray-600 hover:bg-gray-50'}`}
          >
            <Search size={18} />
            Anahtar Kelimeler
          </button>
          <button 
            onClick={() => setActiveTab('audit')}
            className={`w-full flex items-center gap-3 px-4 py-3 rounded-lg text-sm font-medium transition-colors ${activeTab === 'audit' ? 'bg-red-50 text-red-600' : 'text-gray-600 hover:bg-gray-50'}`}
          >
            <CheckCircle size={18} />
            Video Denetimi
          </button>
          <button 
            onClick={() => setActiveTab('competitors')}
            className={`w-full flex items-center gap-3 px-4 py-3 rounded-lg text-sm font-medium transition-colors ${activeTab === 'competitors' ? 'bg-red-50 text-red-600' : 'text-gray-600 hover:bg-gray-50'}`}
          >
            <Users size={18} />
            Rakip Analizi
          </button>
        </nav>

        <div className="absolute bottom-0 w-full md:w-64 p-4 border-t border-gray-100 bg-white">
          <button 
             onClick={() => setActiveTab('settings')}
             className={`w-full flex items-center gap-3 px-4 py-3 rounded-lg text-sm font-medium transition-colors ${activeTab === 'settings' ? 'bg-red-50 text-red-600' : 'text-gray-600 hover:bg-gray-50'}`}
          >
             <Settings size={18} /> Ayarlar
          </button>
        </div>
      </aside>

      {/* Main Content */}
      <main className="flex-1 h-[calc(100vh-4rem)] md:h-screen overflow-y-auto">
        <header className="bg-white border-b border-gray-200 px-8 py-4 sticky top-0 z-0 flex justify-between items-center">
          <h2 className="text-xl font-bold text-gray-800 capitalize">
            {activeTab === 'dashboard' && 'Kanal Genel Bakış'}
            {activeTab === 'keywords' && 'Anahtar Kelime Araştırması'}
            {activeTab === 'audit' && 'Video SEO Denetimi'}
            {activeTab === 'competitors' && 'Rakip Takibi'}
            {activeTab === 'settings' && 'Ayarlar'}
          </h2>
          <div className="flex items-center gap-4">
            <div className="hidden md:block text-right">
              <p className="text-sm font-bold text-gray-800">{userChannel.name}</p>
              <p className="text-xs text-gray-500">{userChannel.subscribers} Abone</p>
            </div>
            <div className="w-10 h-10 rounded-full bg-gray-200 border-2 border-white shadow-sm overflow-hidden cursor-pointer" onClick={() => setActiveTab('settings')}>
              <img src={userChannel.avatar} alt="Avatar" />
            </div>
          </div>
        </header>

        <div className="p-8 pb-24 md:pb-8 max-w-6xl mx-auto">
          {renderContent()}
        </div>
      </main>
    </div>
  );
}
