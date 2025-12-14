# zhiran-profiimport React, { useState, useEffect } from 'react';
import { Facebook, Send, MessageCircle } from 'lucide-react';

const ZhiranProfile = () => {
  const [isVisible, setIsVisible] = useState(false);
  const [hoveredCard, setHoveredCard] = useState(null);

  useEffect(() => {
    setIsVisible(true);
  }, []);

  const socialLinks = [
    {
      id: 'facebook',
      name: 'Facebook',
      username: 'zhiran Y karim',
      icon: Facebook,
      url: 'https://facebook.com/zhiran.Y.karim',
      gradient: 'from-blue-600 to-blue-800',
      color: '#1877F2'
    },
    {
      id: 'telegram',
      name: 'Telegram',
      username: '@zhiran_6',
      icon: Send,
      url: 'https://t.me/zhiran_6',
      gradient: 'from-sky-500 to-blue-600',
      color: '#0088cc'
    },
    {
      id: 'whatsapp',
      name: 'WhatsApp',
      username: '07701503361',
      icon: MessageCircle,
      url: 'https://wa.me/9647701503361',
      gradient: 'from-green-500 to-green-700',
      color: '#25D366'
    }
  ];

  return (
    <div className="min-h-screen bg-gradient-to-br from-green-50 via-pink-50 to-green-100 flex items-center justify-center p-4 relative overflow-hidden">
      {/* Animated Background Elements */}
      <div className="absolute inset-0 overflow-hidden">
        <div className="absolute top-20 left-10 w-72 h-72 bg-green-300 rounded-full mix-blend-multiply filter blur-xl opacity-30 animate-pulse"></div>
        <div className="absolute top-40 right-10 w-72 h-72 bg-pink-300 rounded-full mix-blend-multiply filter blur-xl opacity-30 animate-pulse delay-1000"></div>
        <div className="absolute -bottom-8 left-1/2 w-72 h-72 bg-emerald-300 rounded-full mix-blend-multiply filter blur-xl opacity-30 animate-pulse delay-2000"></div>
      </div>

      <div className={`max-w-2xl w-full relative z-10 transition-all duration-1000 transform ${isVisible ? 'translate-y-0 opacity-100' : 'translate-y-10 opacity-0'}`}>
        {/* Profile Header Card */}
        <div className="bg-white/90 backdrop-blur-lg rounded-3xl shadow-2xl p-8 mb-6 border border-white/20 transform hover:scale-105 transition-transform duration-300">
          <div className="text-center">
            {/* Profile Image */}
            <div className="relative inline-block mb-6">
              <div className="w-40 h-40 bg-gradient-to-br from-green-400 via-emerald-500 to-pink-500 rounded-full p-1 shadow-2xl animate-pulse">
                <div className="w-full h-full bg-white rounded-full overflow-hidden">
                  <img 
                    src="https://i.postimg.cc/7Zn8CZ6B/image.png" 
                    alt="Zhiran Y Karim"
                    className="w-full h-full object-cover"
                  />
                </div>
              </div>
              <div className="absolute -bottom-2 -right-2 w-10 h-10 bg-green-500 rounded-full flex items-center justify-center border-4 border-white shadow-lg">
                <span className="text-white text-xl">✓</span>
              </div>
            </div>

            {/* Name and Title */}
            <h1 className="text-4xl font-bold mb-2 bg-gradient-to-r from-green-600 via-emerald-600 to-pink-600 bg-clip-text text-transparent animate-pulse">
              Zhiran Y Karim
            </h1>
            <p className="text-gray-600 text-lg mb-4 font-medium">بەخێر بێت بۆ ئەکاونتەکانم</p>
            
            {/* Decorative Line */}
            <div className="flex items-center justify-center gap-2 mb-4">
              <div className="h-1 w-20 bg-gradient-to-r from-transparent via-green-500 to-transparent rounded-full"></div>
              <div className="w-2 h-2 bg-pink-500 rounded-full animate-ping"></div>
              <div className="h-1 w-20 bg-gradient-to-r from-transparent via-pink-500 to-transparent rounded-full"></div>
            </div>
          </div>
        </div>

        {/* Social Links Grid */}
        <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
          {socialLinks.map((social, index) => {
            const Icon = social.icon;
            return (
              <a
                key={social.id}
                href={social.url}
                target="_blank"
                rel="noopener noreferrer"
                onMouseEnter={() => setHoveredCard(social.id)}
                onMouseLeave={() => setHoveredCard(null)}
                className={`group bg-white/90 backdrop-blur-lg rounded-2xl p-6 shadow-xl border border-white/20 cursor-pointer transform hover:-translate-y-2 transition-all duration-300 hover:shadow-2xl ${isVisible ? 'translate-y-0 opacity-100' : 'translate-y-10 opacity-0'}`}
                style={{
                  transitionDelay: `${index * 150}ms`
                }}
              >
                <div className="flex flex-col items-center text-center space-y-4">
                  {/* Icon Container with Gradient */}
                  <div className={`relative w-16 h-16 bg-gradient-to-br ${social.gradient} rounded-2xl flex items-center justify-center shadow-lg transform group-hover:rotate-12 transition-all duration-300`}>
                    <Icon 
                      className="w-8 h-8 text-white" 
                      strokeWidth={2.5}
                    />
                    {hoveredCard === social.id && (
                      <div className="absolute inset-0 bg-white/30 rounded-2xl animate-ping"></div>
                    )}
                  </div>

                  {/* Social Name */}
                  <div>
                    <h3 className="font-bold text-lg text-gray-800 mb-1 group-hover:text-transparent group-hover:bg-clip-text group-hover:bg-gradient-to-r group-hover:from-green-600 group-hover:to-pink-600 transition-all">
                      {social.name}
                    </h3>
                    <p className="text-sm text-gray-600 font-medium">
                      {social.username}
                    </p>
                  </div>

                  {/* Animated Button */}
                  <div className={`w-full py-2 px-4 bg-gradient-to-r ${social.gradient} text-white rounded-xl font-semibold text-sm transform group-hover:scale-105 transition-transform duration-300 shadow-md`}>
                    پەیوەندی بکە
                  </div>
                </div>

                {/* Hover Effect Border */}
                <div className={`absolute inset-0 rounded-2xl border-2 border-transparent group-hover:border-gradient-to-r ${social.gradient} opacity-0 group-hover:opacity-100 transition-opacity duration-300`}></div>
              </a>
            );
          })}
        </div>

        {/* Footer Message */}
        <div className={`mt-6 text-center transition-all duration-1000 delay-500 ${isVisible ? 'opacity-100' : 'opacity-0'}`}>
          <p className="text-gray-600 font-medium">
            📱 هەر کاتێک پەیوەندیم پێوە بکە، هەمیشە لە خزمەتتم!
          </p>
        </div>
      </div>

      {/* Floating Animated Elements */}
      <style jsx>{`
        @keyframes float {
          0%, 100% { transform: translateY(0px); }
          50% { transform: translateY(-20px); }
        }
        .animate-float {
          animation: float 3s ease-in-out infinite;
        }
      `}</style>
    </div>
  );
};

export default ZhiranProfile;le 
