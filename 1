<html lang="zh-CN"><head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>国内外 AI Agent 差距：Codex 与 Trae Solo 的对比实践</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&amp;display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        'electric-blue': '#4A90E2',
                        'violet': '#A78BFA',
                        'cyan': '#22D3EE',
                        'warm-purple': '#8B5CF6',
                        'cool-blue': '#0EA5E9',
                    },
                    fontFamily: {
                        'inter': ['Inter', 'sans-serif'],
                    },
                    animation: {
                        'float': 'float 6s ease-in-out infinite',
                        'pulse-glow': 'pulseGlow 3s ease-in-out infinite',
                        'gradient-shift': 'gradientShift 8s ease infinite',
                        'meteor': 'meteor linear infinite',
                        'particle-up': 'particleUp 8s ease-in-out infinite',
                        'particle-down': 'particleDown 8s ease-in-out infinite',
                        'rotate-slow': 'rotateSlow 20s linear infinite',
                        'breath': 'breath 4s ease-in-out infinite',
                        'shimmer': 'shimmer 2s linear infinite',
                    },
                    keyframes: {
                        float: {
                            '0%, 100%': { transform: 'translateY(0px)' },
                            '50%': { transform: 'translateY(-20px)' },
                        },
                        pulseGlow: {
                            '0%, 100%': { opacity: '0.5', boxShadow: '0 0 20px rgba(74, 144, 226, 0.3)' },
                            '50%': { opacity: '1', boxShadow: '0 0 40px rgba(74, 144, 226, 0.6)' },
                        },
                        gradientShift: {
                            '0%': { backgroundPosition: '0% 50%' },
                            '50%': { backgroundPosition: '100% 50%' },
                            '100%': { backgroundPosition: '0% 50%' },
                        },
                        meteor: {
                            '0%': { transform: 'translateX(0) translateY(0)', opacity: '1' },
                            '100%': { transform: 'translateX(-500px) translateY(500px)', opacity: '0' },
                        },
                        particleUp: {
                            '0%': { transform: 'translateY(100vh)', opacity: '0' },
                            '10%': { opacity: '1' },
                            '90%': { opacity: '1' },
                            '100%': { transform: 'translateY(-100vh)', opacity: '0' },
                        },
                        particleDown: {
                            '0%': { transform: 'translateY(-100vh)', opacity: '0' },
                            '10%': { opacity: '1' },
                            '90%': { opacity: '1' },
                            '100%': { transform: 'translateY(100vh)', opacity: '0' },
                        },
                        rotateSlow: {
                            '0%': { transform: 'rotate(0deg)' },
                            '100%': { transform: 'rotate(360deg)' },
                        },
                        breath: {
                            '0%, 100%': { opacity: '0.4', transform: 'scale(1)' },
                            '50%': { opacity: '0.8', transform: 'scale(1.05)' },
                        },
                        shimmer: {
                            '0%': { backgroundPosition: '-200% 0' },
                            '100%': { backgroundPosition: '200% 0' },
                        },
                    },
                },
            }
        }
    </script>
    <style type="text/tailwindcss">
        @layer utilities {
            .glass {
                background: rgba(255, 255, 255, 0.05);
                backdrop-filter: blur(24px);
                -webkit-backdrop-filter: blur(24px);
                border: 1px solid rgba(255, 255, 255, 0.1);
                box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
            }
            .glass-strong {
                background: rgba(255, 255, 255, 0.08);
                backdrop-filter: blur(40px);
                -webkit-backdrop-filter: blur(40px);
                border: 1px solid rgba(255, 255, 255, 0.15);
                box-shadow: 0 8px 32px rgba(0, 0, 0, 0.4);
            }
            .glass-hover {
                transition: all 0.3s ease;
            }
            .glass-hover:hover {
                background: rgba(255, 255, 255, 0.12);
                backdrop-filter: blur(32px);
                -webkit-backdrop-filter: blur(32px);
                border-color: rgba(255, 255, 255, 0.25);
                box-shadow: 0 12px 48px rgba(74, 144, 226, 0.3);
                transform: translateY(-4px);
            }
            .text-gradient {
                background: linear-gradient(135deg, #4A90E2 0%, #A78BFA 50%, #22D3EE 100%);
                background-size: 200% 200%;
                -webkit-background-clip: text;
                -webkit-text-fill-color: transparent;
                background-clip: text;
                animation: gradientShift 8s ease infinite;
            }
            .text-gradient-warm {
                background: linear-gradient(135deg, #8B5CF6 0%, #A78BFA 100%);
                -webkit-background-clip: text;
                -webkit-text-fill-color: transparent;
                background-clip: text;
            }
            .text-gradient-cool {
                background: linear-gradient(135deg, #0EA5E9 0%, #22D3EE 100%);
                -webkit-background-clip: text;
                -webkit-text-fill-color: transparent;
                background-clip: text;
            }
            .bg-stars {
                background: radial-gradient(ellipse at bottom, #1B2838 0%, #090A0F 100%);
            }
            .btn-gradient {
                background: linear-gradient(135deg, #4A90E2 0%, #A78BFA 100%);
                position: relative;
                overflow: hidden;
            }
            .btn-gradient::before {
                content: '';
                position: absolute;
                top: 0;
                left: -100%;
                width: 100%;
                height: 100%;
                background: linear-gradient(90deg, transparent, rgba(255,255,255,0.2), transparent);
                animation: shimmer 2s linear infinite;
            }
            .btn-glass {
                background: rgba(255, 255, 255, 0.05);
                backdrop-filter: blur(20px);
                border: 1px solid rgba(255, 255, 255, 0.2);
            }
            .section {
                height: 100vh;
                width: 100%;
                position: relative;
                overflow: hidden;
            }
            .star {
                position: absolute;
                background: white;
                border-radius: 50%;
            }
            .nebula {
                position: absolute;
                border-radius: 50%;
                filter: blur(60px);
                opacity: 0.3;
            }
            .code-stream {
                font-family: 'Courier New', monospace;
                font-size: 10px;
                opacity: 0.1;
                writing-mode: vertical-rl;
            }
        }
    </style>
</head>
<body class="font-inter bg-stars text-white overflow-x-hidden">
    <!-- 星空背景容器 -->
    <div id="stars-container" class="fixed inset-0 pointer-events-none z-0"></div>
    
    <!-- 星云背景 -->
    <div class="nebula w-96 h-96 bg-electric-blue/20 top-20 -left-48 fixed"></div>
    <div class="nebula w-80 h-80 bg-violet/20 top-1/2 -right-40 fixed"></div>
    <div class="nebula w-64 h-64 bg-cyan/15 bottom-20 left-1/3 fixed"></div>

    <!-- 导航指示器 -->
    <div class="fixed right-8 top-1/2 -translate-y-1/2 z-50 flex flex-col gap-3">
        <div class="nav-dot w-3 h-3 rounded-full bg-white/30 cursor-pointer transition-all duration-300 hover:bg-white/60" data-section="0"></div>
        <div class="nav-dot w-3 h-3 rounded-full bg-white/30 cursor-pointer transition-all duration-300 hover:bg-white/60" data-section="1"></div>
        <div class="nav-dot w-3 h-3 rounded-full bg-white/30 cursor-pointer transition-all duration-300 hover:bg-white/60" data-section="2"></div>
        <div class="nav-dot w-3 h-3 rounded-full bg-white/30 cursor-pointer transition-all duration-300 hover:bg-white/60" data-section="3"></div>
        <div class="nav-dot w-3 h-3 rounded-full bg-white/30 cursor-pointer transition-all duration-300 hover:bg-white/60" data-section="4"></div>
        <div class="nav-dot w-3 h-3 rounded-full bg-white/30 cursor-pointer transition-all duration-300 hover:bg-white/60" data-section="5"></div>
        <div class="nav-dot w-3 h-3 rounded-full bg-white/30 cursor-pointer transition-all duration-300 hover:bg-white/60" data-section="6"></div>
    </div>

    <!-- 第1页：Hero首页 -->
    <section class="section flex items-center justify-center" id="section-0">
        <!-- 代码流光线阵 -->
        <div class="absolute bottom-0 left-0 right-0 h-32 overflow-hidden opacity-30">
            <div class="flex justify-around">
                <div class="code-stream text-cyan">function init() { const ai = new Agent(); return ai.run(); }</div>
                <div class="code-stream text-violet">class Codex extends AI { generate() { return super.code(); } }</div>
                <div class="code-stream text-cyan">const trae = createAgent('solo'); trae.free = true;</div>
                <div class="code-stream text-violet">interface Comparison { model: Quality; cost: Price; }</div>
                <div class="code-stream text-cyan">async function build() { await ai.compile(); deploy(); }</div>
                <div class="code-stream text-violet">export { Agent, Codex, TraeSolo };</div>
            </div>
        </div>

        <div class="container mx-auto px-8 text-center relative z-10">
            <!-- 中央图形容器 -->
            <div class="relative w-64 h-64 mx-auto mb-12">
                <div class="absolute inset-0 glass-strong rounded-full animate-rotate-slow">
                    <div class="absolute inset-4 rounded-full border border-white/10"></div>
                </div>
                
                <!-- Codex 青蓝色折线 -->
                <svg class="absolute left-0 top-1/2 -translate-y-1/2 w-32 h-32" viewBox="0 0 100 100">
                    <path d="M10 50 L30 30 L50 50 L70 20" stroke="#22D3EE" stroke-width="3" fill="none" stroke-linecap="round" class="animate-pulse-glow"></path>
                    <circle cx="10" cy="50" r="4" fill="#22D3EE" class="animate-breath"></circle>
                    <circle cx="30" cy="30" r="4" fill="#22D3EE" class="animate-breath" style="animation-delay: 0.5s"></circle>
                    <circle cx="50" cy="50" r="4" fill="#22D3EE" class="animate-breath" style="animation-delay: 1s"></circle>
                    <circle cx="70" cy="20" r="4" fill="#22D3EE" class="animate-breath" style="animation-delay: 1.5s"></circle>
                </svg>
                
                <!-- Trae Solo 紫蓝渐变涟漪 -->
                <svg class="absolute right-0 top-1/2 -translate-y-1/2 w-32 h-32" viewBox="0 0 100 100">
                    <circle cx="70" cy="50" r="30" stroke="url(#purpleGradient)" stroke-width="2" fill="none" opacity="0.3" class="animate-pulse"></circle>
                    <circle cx="70" cy="50" r="20" stroke="url(#purpleGradient)" stroke-width="2" fill="none" opacity="0.5" class="animate-pulse" style="animation-delay: 0.3s"></circle>
                    <circle cx="70" cy="50" r="10" stroke="url(#purpleGradient)" stroke-width="2" fill="none" opacity="0.8" class="animate-pulse" style="animation-delay: 0.6s"></circle>
                    <defs>
                        <linearGradient id="purpleGradient" x1="0%" y1="0%" x2="100%" y2="100%">
                            <stop offset="0%" stop-color="#8B5CF6"></stop>
                            <stop offset="100%" stop-color="#A78BFA"></stop>
                        </linearGradient>
                    </defs>
                </svg>
                
                <!-- 光桥连接 -->
                <div class="absolute left-1/2 top-1/2 -translate-x-1/2 -translate-y-1/2 w-20 h-1 bg-gradient-to-r from-cyan via-white to-violet rounded-full opacity-80 animate-pulse"></div>
                
                <!-- 粒子交换 -->
                <div class="absolute left-1/2 top-1/2 w-2 h-2 bg-cyan rounded-full animate-float" style="animation-duration: 3s"></div>
                <div class="absolute left-1/2 top-1/2 w-2 h-2 bg-violet rounded-full animate-float" style="animation-duration: 4s; animation-delay: 1s"></div>
            </div>

            <!-- 标题 -->
            <h1 class="text-5xl md:text-7xl font-black mb-6 text-gradient leading-tight">
                国内外 AI Agent 差距
            </h1>
            <h2 class="text-2xl md:text-3xl font-bold mb-4 text-gradient">
                Codex 与 Trae Solo 的对比实践
            </h2>
            <p class="text-xl text-white/60 mb-12 max-w-2xl mx-auto">
                免费便捷 vs 顶尖性能，你的生产力该如何选择？
            </p>

            <!-- 按钮组 -->
            <div class="flex flex-col sm:flex-row gap-6 justify-center">
                <button class="btn-gradient px-10 py-4 rounded-xl font-semibold text-lg glass-hover transition-all duration-300">
                    查看详细对比
                </button>
                <button class="btn-glass px-10 py-4 rounded-xl font-semibold text-lg glass-hover transition-all duration-300">
                    观看案例演示
                </button>
            </div>
        </div>
    </section>

    <!-- 第2页：国内AI Agent优势 -->
    <section class="section flex items-center justify-center" id="section-1">
        <!-- 暖紫色光粒子 -->
        <div id="warm-particles" class="absolute inset-0 pointer-events-none"></div>

        <div class="container mx-auto px-8 relative z-10">
            <h2 class="text-4xl md:text-5xl font-bold text-center mb-16 text-gradient-warm">
                国产之光：免费、便捷、随时随地可用
            </h2>

            <div class="flex flex-col lg:flex-row items-center justify-center gap-16">
                <!-- 左侧：手机+电脑界面 -->
                <div class="relative">
                    <!-- 电脑 -->
                    <div class="glass-strong rounded-2xl p-4 w-80 animate-float">
                        <div class="bg-black/40 rounded-xl p-4 h-48 flex items-center justify-center">
                            <div class="text-center">
                                <div class="w-16 h-16 mx-auto mb-3 rounded-xl bg-gradient-to-br from-warm-purple to-violet flex items-center justify-center">
                                    <svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"></path>
                                    </svg>
                                </div>
                                <p class="text-white/80 text-sm">点击启动 Trae Solo</p>
                                <p class="text-white/50 text-xs mt-1">无需复杂配置</p>
                            </div>
                        </div>
                        <div class="h-2 bg-white/10 rounded-full mt-3"></div>
                    </div>
                    
                    <!-- 手机 -->
                    <div class="glass-strong rounded-3xl p-3 w-40 absolute -bottom-8 -left-12 animate-float" style="animation-delay: 1s">
                        <div class="bg-black/40 rounded-2xl p-3 h-72 flex flex-col items-center justify-center">
                            <div class="w-12 h-12 rounded-full bg-gradient-to-br from-warm-purple to-violet flex items-center justify-center mb-3">
                                <svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 18h.01M8 21h8a2 2 0 002-2V5a2 2 0 00-2-2H8a2 2 0 00-2 2v14a2 2 0 002 2z"></path>
                                </svg>
                            </div>
                            <p class="text-white/80 text-xs text-center">移动端<br>随时可用</p>
                        </div>
                    </div>
                </div>

                <!-- 右侧：文字说明 -->
                <div class="space-y-6 max-w-md">
                    <!-- 图标 -->
                    <div class="w-20 h-20 glass-strong rounded-2xl flex items-center justify-center mb-8 animate-breath">
                        <svg class="w-12 h-12 text-warm-purple" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"></path>
                            <text x="12" y="15" text-anchor="middle" fill="currentColor" font-size="8" font-weight="bold">免</text>
                        </svg>
                    </div>

                    <div class="space-y-4">
                        <div class="flex items-center gap-4 glass rounded-xl p-4 glass-hover">
                            <div class="w-10 h-10 rounded-lg bg-warm-purple/20 flex items-center justify-center">
                                <svg class="w-5 h-5 text-warm-purple" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path>
                                </svg>
                            </div>
                            <div>
                                <h3 class="font-semibold text-white">完全免费</h3>
                                <p class="text-white/50 text-sm">零成本使用，无隐藏费用</p>
                            </div>
                        </div>

                        <div class="flex items-center gap-4 glass rounded-xl p-4 glass-hover">
                            <div class="w-10 h-10 rounded-lg bg-warm-purple/20 flex items-center justify-center">
                                <svg class="w-5 h-5 text-warm-purple" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 12a9 9 0 01-9 9m9-9a9 9 0 00-9-9m9 9H3m9 9a9 9 0 01-9-9m9 9c1.657 0 3-4.03 3-9s-1.343-9-3-9m0 18c-1.657 0-3-4.03-3-9s1.343-9 3-9m-9 9a9 9 0 019-9"></path>
                                </svg>
                            </div>
                            <div>
                                <h3 class="font-semibold text-white">无需魔法</h3>
                                <p class="text-white/50 text-sm">国内直接访问，畅通无阻</p>
                            </div>
                        </div>

                        <div class="flex items-center gap-4 glass rounded-xl p-4 glass-hover">
                            <div class="w-10 h-10 rounded-lg bg-warm-purple/20 flex items-center justify-center">
                                <svg class="w-5 h-5 text-warm-purple" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M18.364 5.636l-3.536 3.536m0 5.656l3.536 3.536M9.172 9.172L5.636 5.636m3.536 9.192l-3.536 3.536M21 12a9 9 0 11-18 0 9 9 0 0118 0zm-5 0a4 4 0 11-8 0 4 4 0 018 0z"></path>
                                </svg>
                            </div>
                            <div>
                                <h3 class="font-semibold text-white">注册即用</h3>
                                <p class="text-white/50 text-sm">简单注册，即刻开始创作</p>
                            </div>
                        </div>

                        <div class="flex items-center gap-4 glass rounded-xl p-4 glass-hover">
                            <div class="w-10 h-10 rounded-lg bg-warm-purple/20 flex items-center justify-center">
                                <svg class="w-5 h-5 text-warm-purple" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"></path>
                                </svg>
                            </div>
                            <div>
                                <h3 class="font-semibold text-white">响应迅速</h3>
                                <p class="text-white/50 text-sm">国内服务器，毫秒级响应</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 第3页：国内AI Agent劣势 -->
    <section class="section flex items-center justify-center" id="section-2">
        <div class="container mx-auto px-8 relative z-10">
            <h2 class="text-4xl md:text-5xl font-bold text-center mb-16 text-white">
                大模型能力滞后，<span class="text-orange-400">生成质量</span>与排队困境
            </h2>

            <div class="flex flex-col items-center max-w-4xl mx-auto">
                <!-- 图标 -->
                <div class="w-20 h-20 glass-strong rounded-2xl flex items-center justify-center mb-8 animate-breath" style="border-color: rgba(251, 146, 60, 0.3);">
                    <svg class="w-12 h-12 text-orange-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z" stroke-dasharray="2 2"></path>
                        <rect x="6" y="14" width="4" height="4" fill="currentColor" opacity="0.3"></rect>
                        <rect x="14" y="14" width="4" height="4" fill="currentColor" opacity="0.3"></rect>
                        <rect x="10" y="10" width="4" height="4" fill="currentColor" opacity="0.3"></rect>
                    </svg>
                </div>

                <!-- 简陋小程序截图卡片 -->
                <div class="glass-strong rounded-2xl p-6 w-full max-w-lg transition-all duration-300 hover:scale-[1.02]" id="poor-quality-card" style="border-color: rgba(239, 68, 68, 0.2); box-shadow: 0 0 40px rgba(239, 68, 68, 0.1);">
                    <div class="text-xs text-white/40 mb-3">Trae Solo 生成的小程序界面</div>
                    
                    <!-- 简陋界面 - 用CSS纯绘制 -->
                    <div class="bg-gray-800 rounded-xl p-4 h-80 relative overflow-hidden" id="poor-ui">
                        <!-- 简陋的标题栏 -->
                        <div class="bg-gray-700 p-2 rounded mb-4">
                            <div class="w-24 h-4 bg-gray-600 rounded"></div>
                        </div>
                        
                        <!-- 布局松散的按钮 -->
                        <div class="space-y-3 mb-4">
                            <button class="w-full bg-gray-600 text-white/70 py-2 px-4 rounded text-left text-sm">
                                按钮一
                            </button>
                            <button class="w-3/4 bg-gray-600 text-white/70 py-2 px-4 rounded text-left text-sm ml-4">
                                按钮二（位置偏移）
                            </button>
                            <button class="w-1/2 bg-gray-600 text-white/70 py-2 px-4 rounded text-left text-sm">
                                按钮三
                            </button>
                        </div>
                        
                        <!-- 粗糙的输入框 -->
                        <div class="mb-4">
                            <div class="text-xs text-white/40 mb-1">输入框：</div>
                            <input type="text" placeholder="请输入..." class="w-full bg-gray-700 border-2 border-gray-500 rounded p-2 text-white/60 text-sm">
                        </div>
                        
                        <!-- 元素大小不一 -->
                        <div class="flex gap-2 mb-4">
                            <div class="w-12 h-12 bg-gray-600 rounded"></div>
                            <div class="w-20 h-8 bg-gray-600 rounded mt-2"></div>
                            <div class="w-8 h-16 bg-gray-600 rounded"></div>
                        </div>
                        
                        <!-- 文字排版混乱 -->
                        <div class="text-xs text-white/30">
                            这是一段很长的文字没有换行排版混乱间距不对字体大小不一看起来很不舒服...
                        </div>
                        
                        <!-- 像素化抖动效果层 -->
                        <div class="absolute inset-0 bg-gradient-to-r from-transparent via-red-500/5 to-transparent opacity-0 transition-opacity duration-300" id="pixel-overlay"></div>
                    </div>
                </div>

                <!-- 文字说明 -->
                <div class="mt-8 text-center max-w-2xl">
                    <p class="text-white/70 text-lg leading-relaxed">
                        模型处于<span class="text-orange-400 font-semibold">第二、三梯队</span>，复杂逻辑生成质量低，
                        高峰时段需<span class="text-orange-400 font-semibold">长时间排队</span>，输出内容过于简陋，
                        难以满足专业开发需求。
                    </p>
                </div>
            </div>
        </div>
    </section>

    <!-- 第4页：国外AI Agent优势 -->
    <section class="section flex items-center justify-center" id="section-3">
        <!-- 代码流光 -->
        <div class="absolute inset-0 pointer-events-none overflow-hidden">
            <div class="absolute top-1/4 left-1/4 w-64 h-64 border border-cyan/20 rounded-full animate-rotate-slow"></div>
            <div class="absolute top-1/3 right-1/4 w-48 h-48 border border-cyan/10 rounded-full animate-rotate-slow" style="animation-direction: reverse;"></div>
        </div>

        <div class="container mx-auto px-8 relative z-10">
            <h2 class="text-4xl md:text-5xl font-bold text-center mb-16 text-gradient-cool">
                第一梯队模型：极致生成能力与<span class="text-cyan">前沿体验</span>
            </h2>

            <div class="flex flex-col lg:flex-row-reverse items-center justify-center gap-16">
                <!-- 右侧：精致小程序截图卡片 -->
                <div class="relative">
                    <!-- 旋转代码流光 -->
                    <div class="absolute -inset-8 border-2 border-cyan/20 rounded-3xl animate-rotate-slow opacity-50"></div>
                    <div class="absolute -inset-4 border border-cyan/30 rounded-3xl animate-rotate-slow opacity-30" style="animation-direction: reverse;"></div>
                    
                    <div class="glass-strong rounded-2xl p-6 w-full max-w-lg relative z-10 transition-all duration-500 hover:scale-105 hover:shadow-2xl hover:shadow-cyan/20" id="quality-card">
                        <div class="text-xs text-cyan/60 mb-3">Codex 生成的小程序界面</div>
                        
                        <!-- 精致界面 - 用CSS纯绘制 -->
                        <div class="bg-gradient-to-br from-slate-900 to-slate-800 rounded-xl p-5 h-80 relative overflow-hidden">
                            <!-- 精致的导航栏 -->
                            <div class="flex items-center justify-between mb-6">
                                <div class="flex items-center gap-3">
                                    <div class="w-8 h-8 rounded-lg bg-gradient-to-br from-cyan to-blue-500 flex items-center justify-center">
                                        <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"></path>
                                        </svg>
                                    </div>
                                    <span class="font-semibold text-white">智能工作台</span>
                                </div>
                                <div class="flex gap-2">
                                    <div class="w-3 h-3 rounded-full bg-red-500"></div>
                                    <div class="w-3 h-3 rounded-full bg-yellow-500"></div>
                                    <div class="w-3 h-3 rounded-full bg-green-500"></div>
                                </div>
                            </div>
                            
                            <!-- 精美的卡片布局 -->
                            <div class="grid grid-cols-2 gap-3 mb-5">
                                <div class="bg-white/5 rounded-xl p-3 border border-white/10 hover:border-cyan/50 transition-colors">
                                    <div class="w-8 h-8 rounded-lg bg-cyan/20 flex items-center justify-center mb-2">
                                        <svg class="w-4 h-4 text-cyan" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"></path>
                                        </svg>
                                    </div>
                                    <div class="text-xs text-white/80 font-medium">数据分析</div>
                                    <div class="text-[10px] text-cyan">128 项指标</div>
                                </div>
                                <div class="bg-white/5 rounded-xl p-3 border border-white/10 hover:border-cyan/50 transition-colors">
                                    <div class="w-8 h-8 rounded-lg bg-purple-500/20 flex items-center justify-center mb-2">
                                        <svg class="w-4 h-4 text-purple-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 20l4-16m4 4l4 4-4 4M6 16l-4-4 4-4"></path>
                                        </svg>
                                    </div>
                                    <div class="text-xs text-white/80 font-medium">代码生成</div>
                                    <div class="text-[10px] text-purple-400">实时编译</div>
                                </div>
                            </div>
                            
                            <!-- 精致的输入框 -->
                            <div class="relative mb-4">
                                <input type="text" placeholder="输入您的需求..." class="w-full bg-white/5 border border-white/20 rounded-xl py-3 px-4 text-white/90 text-sm placeholder-white/40 focus:border-cyan/50 focus:outline-none transition-colors">
                                <button class="absolute right-2 top-1/2 -translate-y-1/2 w-8 h-8 rounded-lg bg-gradient-to-r from-cyan to-blue-500 flex items-center justify-center">
                                    <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14 5l7 7m0 0l-7 7m7-7H3"></path>
                                    </svg>
                                </button>
                            </div>
                            
                            <!-- 精美的进度条 -->
                            <div class="space-y-2">
                                <div class="flex justify-between text-[10px]">
                                    <span class="text-white/60">模型加载</span>
                                    <span class="text-cyan">98%</span>
                                </div>
                                <div class="h-1.5 bg-white/10 rounded-full overflow-hidden">
                                    <div class="h-full w-[98%] bg-gradient-to-r from-cyan to-blue-500 rounded-full"></div>
                                </div>
                            </div>
                            
                            <!-- 微妙的光泽效果 -->
                            <div class="absolute inset-0 bg-gradient-to-br from-white/5 via-transparent to-cyan/5 pointer-events-none"></div>
                        </div>
                    </div>
                </div>

                <!-- 左侧：文字说明 -->
                <div class="space-y-6 max-w-md">
                    <!-- 钻石图标 -->
                    <div class="w-20 h-20 glass-strong rounded-2xl flex items-center justify-center mb-8 animate-breath">
                        <div class="relative">
                            <svg class="w-12 h-12 text-cyan" fill="currentColor" viewBox="0 0 24 24">
                                <path d="M12 2L2 9l10 13 10-13-10-7zm0 2.5L18.5 9H5.5L12 4.5z" opacity="0.3"></path>
                                <path d="M12 4.5L5.5 9h13L12 4.5z" fill="url(#diamondGradient)"></path>
                                <defs>
                                    <linearGradient id="diamondGradient" x1="0%" y1="0%" x2="100%" y2="100%">
                                        <stop offset="0%" stop-color="#22D3EE"></stop>
                                        <stop offset="100%" stop-color="#0EA5E9"></stop>
                                    </linearGradient>
                                </defs>
                            </svg>
                            <!-- 光环 -->
                            <div class="absolute -inset-2 border border-cyan/30 rounded-full animate-rotate-slow"></div>
                            <div class="absolute -inset-4 border border-cyan/20 rounded-full animate-rotate-slow" style="animation-direction: reverse;"></div>
                            <div class="absolute -inset-6 border border-cyan/10 rounded-full animate-rotate-slow" style="animation-duration: 15s;"></div>
                        </div>
                    </div>

                    <div class="space-y-4">
                        <div class="flex items-start gap-4 glass rounded-xl p-4 glass-hover">
                            <div class="w-10 h-10 rounded-lg bg-cyan/20 flex items-center justify-center flex-shrink-0">
                                <svg class="w-5 h-5 text-cyan" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4M7.835 4.697a3.42 3.42 0 001.946-.806 3.42 3.42 0 014.438 0 3.42 3.42 0 001.946.806 3.42 3.42 0 013.138 3.138 3.42 3.42 0 00.806 1.946 3.42 3.42 0 010 4.438 3.42 3.42 0 00-.806 1.946 3.42 3.42 0 01-3.138 3.138 3.42 3.42 0 00-1.946.806 3.42 3.42 0 01-4.438 0 3.42 3.42 0 00-1.946-.806 3.42 3.42 0 01-3.138-3.138 3.42 3.42 0 00-.806-1.946 3.42 3.42 0 010-4.438 3.42 3.42 0 00.806-1.946 3.42 3.42 0 013.138-3.138z"></path>
                                </svg>
                            </div>
                            <div>
                                <h3 class="font-semibold text-white">第一梯队大模型</h3>
                                <p class="text-white/50 text-sm">接入全球领先模型，智能程度顶尖</p>
                            </div>
                        </div>

                        <div class="flex items-start gap-4 glass rounded-xl p-4 glass-hover">
                            <div class="w-10 h-10 rounded-lg bg-cyan/20 flex items-center justify-center flex-shrink-0">
                                <svg class="w-5 h-5 text-cyan" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 20l4-16m4 4l4 4-4 4M6 16l-4-4 4-4"></path>
                                </svg>
                            </div>
                            <div>
                                <h3 class="font-semibold text-white">专业级代码质量</h3>
                                <p class="text-white/50 text-sm">生成结果接近专业开发者水平</p>
                            </div>
                        </div>

                        <div class="flex items-start gap-4 glass rounded-xl p-4 glass-hover">
                            <div class="w-10 h-10 rounded-lg bg-cyan/20 flex items-center justify-center flex-shrink-0">
                                <svg class="w-5 h-5 text-cyan" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19.428 15.428a2 2 0 00-1.022-.547l-2.387-.477a6 6 0 00-3.86.517l-.318.158a6 6 0 01-3.86.517L6.05 15.21a2 2 0 00-1.806.547M8 4h8l-1 1v5.172a2 2 0 00.586 1.414l5 5c1.26 1.26.367 3.414-1.415 3.414H4.828c-1.782 0-2.674-2.154-1.414-3.414l5-5A2 2 0 009 10.172V5L8 4z"></path>
                                </svg>
                            </div>
                            <div>
                                <h3 class="font-semibold text-white">复杂应用构建</h3>
                                <p class="text-white/50 text-sm">支持大型项目与复杂逻辑实现</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 第5页：国外AI Agent劣势 -->
    <section class="section flex items-center justify-center" id="section-4">
        <!-- 暗红色粒子向下沉降 -->
        <div id="red-particles" class="absolute inset-0 pointer-events-none"></div>

        <div class="container mx-auto px-8 relative z-10">
            <h2 class="text-4xl md:text-5xl font-bold text-center mb-16 text-white">
                昂贵、受限、<span class="text-red-400">获取门槛高</span>
            </h2>

            <div class="flex flex-col md:flex-row items-center justify-center gap-8 max-w-5xl mx-auto">
                <!-- 卡片1：价格昂贵 -->
                <div class="glass-strong rounded-2xl p-6 w-full max-w-sm glass-hover group" id="card-cost">
                    <div class="w-16 h-16 rounded-2xl bg-red-500/10 flex items-center justify-center mb-6 mx-auto group-hover:bg-red-500/20 transition-colors">
                        <svg class="w-8 h-8 text-red-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path>
                            <line x1="4" y1="4" x2="20" y2="20" stroke="currentColor" stroke-width="2" stroke-linecap="round" opacity="0.5"></line>
                        </svg>
                    </div>
                    <h3 class="text-xl font-bold text-center mb-3 text-white">价格昂贵</h3>
                    <p class="text-white/60 text-center text-sm leading-relaxed">
                        月费制订阅 + 高额 API 调用成本<br>
                        专业版每月 $20+，企业级更贵
                    </p>
                    <div class="mt-4 flex justify-center gap-2">
                        <span class="px-3 py-1 rounded-full bg-red-500/10 text-red-400 text-xs">月费</span>
                        <span class="px-3 py-1 rounded-full bg-red-500/10 text-red-400 text-xs">按量计费</span>
                    </div>
                </div>

                <!-- 卡片2：可能被封禁 -->
                <div class="glass-strong rounded-2xl p-6 w-full max-w-sm glass-hover group" id="card-ban">
                    <div class="w-16 h-16 rounded-2xl bg-red-500/10 flex items-center justify-center mb-6 mx-auto group-hover:bg-red-500/20 transition-colors">
                        <svg class="w-8 h-8 text-red-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 15a4 4 0 004 4h9a5 5 0 10-.1-9.999 5.002 5.002 0 10-9.78 2.096A4.001 4.001 0 003 15z"></path>
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z"></path>
                        </svg>
                    </div>
                    <h3 class="text-xl font-bold text-center mb-3 text-white">可能被封禁</h3>
                    <p class="text-white/60 text-center text-sm leading-relaxed">
                        IP 限制 + 地区政策风险<br>
                        账号随时可能被限制或封禁
                    </p>
                    <div class="mt-4 flex justify-center gap-2">
                        <span class="px-3 py-1 rounded-full bg-red-500/10 text-red-400 text-xs">IP限制</span>
                        <span class="px-3 py-1 rounded-full bg-red-500/10 text-red-400 text-xs">政策风险</span>
                    </div>
                </div>

                <!-- 卡片3：获取麻烦 -->
                <div class="glass-strong rounded-2xl p-6 w-full max-w-sm glass-hover group" id="card-access">
                    <div class="w-16 h-16 rounded-2xl bg-red-500/10 flex items-center justify-center mb-6 mx-auto group-hover:bg-red-500/20 transition-colors">
                        <svg class="w-8 h-8 text-red-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z"></path>
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7.879 7.879l8.242 8.242" stroke-dasharray="2 2"></path>
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16.121 7.879L7.879 16.121" stroke-dasharray="2 2"></path>
                        </svg>
                    </div>
                    <h3 class="text-xl font-bold text-center mb-3 text-white">获取途径麻烦</h3>
                    <p class="text-white/60 text-center text-sm leading-relaxed">
                        海外手机号 + 外币支付<br>
                        需要复杂的注册与验证流程
                    </p>
                    <div class="mt-4 flex justify-center gap-2">
                        <span class="px-3 py-1 rounded-full bg-red-500/10 text-red-400 text-xs">海外注册</span>
                        <span class="px-3 py-1 rounded-full bg-red-500/10 text-red-400 text-xs">支付困难</span>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 第6页：详细对比矩阵 -->
    <section class="section flex items-center justify-center" id="section-5">
        <div class="container mx-auto px-8 relative z-10">
            <h2 class="text-4xl md:text-5xl font-bold text-center mb-12 text-gradient">
                一目了然：Codex vs Trae Solo 全面对比
            </h2>

            <!-- 品牌图标 -->
            <div class="flex justify-center gap-32 mb-8">
                <div class="relative">
                    <div class="w-16 h-16 glass-strong rounded-2xl flex items-center justify-center animate-pulse-glow">
                        <span class="text-2xl font-bold text-gradient-warm">T</span>
                    </div>
                    <div class="absolute -inset-2 rounded-2xl border border-warm-purple/30 animate-ping opacity-30"></div>
                </div>
                <div class="relative">
                    <div class="w-16 h-16 glass-strong rounded-2xl flex items-center justify-center animate-pulse-glow" style="animation-delay: 1s;">
                        <span class="text-2xl font-bold text-gradient-cool">C</span>
                    </div>
                    <div class="absolute -inset-2 rounded-2xl border border-cyan/30 animate-ping opacity-30" style="animation-delay: 1s;"></div>
                </div>
            </div>

            <!-- 对比表格 -->
            <div class="glass-strong rounded-2xl p-6 max-w-5xl mx-auto overflow-x-auto">
                <table class="w-full">
                    <thead>
                        <tr class="border-b border-white/10">
                            <th class="py-4 px-4 text-left text-white/60 font-medium">对比维度</th>
                            <th class="py-4 px-4 text-center">
                                <span class="text-gradient-warm font-bold">Trae Solo</span>
                                <span class="text-white/40 text-sm block">国产</span>
                            </th>
                            <th class="py-4 px-4 text-center">
                                <span class="text-gradient-cool font-bold">Codex</span>
                                <span class="text-white/40 text-sm block">国外</span>
                            </th>
                        </tr>
                    </thead>
                    <tbody>
                        <!-- 模型能力 -->
                        <tr class="border-b border-white/5">
                            <td class="py-4 px-4 text-white/80">模型能力</td>
                            <td class="py-4 px-4">
                                <div class="flex items-center justify-center gap-2">
                                    <div class="w-32 h-3 bg-white/10 rounded-full overflow-hidden">
                                        <div class="h-full w-2/5 bg-gradient-to-r from-warm-purple to-violet rounded-full"></div>
                                    </div>
                                    <span class="text-white/60 text-sm">40%</span>
                                </div>
                            </td>
                            <td class="py-4 px-4">
                                <div class="flex items-center justify-center gap-2">
                                    <div class="w-32 h-3 bg-white/10 rounded-full overflow-hidden">
                                        <div class="h-full w-full bg-gradient-to-r from-cool-blue to-cyan rounded-full"></div>
                                    </div>
                                    <span class="text-white/60 text-sm">95%</span>
                                </div>
                            </td>
                        </tr>
                        <!-- 生成质量 -->
                        <tr class="border-b border-white/5">
                            <td class="py-4 px-4 text-white/80">生成质量</td>
                            <td class="py-4 px-4">
                                <div class="flex items-center justify-center gap-2">
                                    <div class="w-32 h-3 bg-white/10 rounded-full overflow-hidden">
                                        <div class="h-full w-1/3 bg-gradient-to-r from-warm-purple to-violet rounded-full"></div>
                                    </div>
                                    <span class="text-white/60 text-sm">35%</span>
                                </div>
                            </td>
                            <td class="py-4 px-4">
                                <div class="flex items-center justify-center gap-2">
                                    <div class="w-32 h-3 bg-white/10 rounded-full overflow-hidden">
                                        <div class="h-full w-[90%] bg-gradient-to-r from-cool-blue to-cyan rounded-full"></div>
                                    </div>
                                    <span class="text-white/60 text-sm">90%</span>
                                </div>
                            </td>
                        </tr>
                        <!-- 响应速度 -->
                        <tr class="border-b border-white/5">
                            <td class="py-4 px-4 text-white/80">响应速度</td>
                            <td class="py-4 px-4">
                                <div class="flex items-center justify-center gap-2">
                                    <div class="w-32 h-3 bg-white/10 rounded-full overflow-hidden">
                                        <div class="h-full w-4/5 bg-gradient-to-r from-warm-purple to-violet rounded-full"></div>
                                    </div>
                                    <span class="text-white/60 text-sm">80%</span>
                                </div>
                            </td>
                            <td class="py-4 px-4">
                                <div class="flex items-center justify-center gap-2">
                                    <div class="w-32 h-3 bg-white/10 rounded-full overflow-hidden">
                                        <div class="h-full w-3/5 bg-gradient-to-r from-cool-blue to-cyan rounded-full"></div>
                                    </div>
                                    <span class="text-white/60 text-sm">60%</span>
                                </div>
                            </td>
                        </tr>
                        <!-- 费用 -->
                        <tr class="border-b border-white/5">
                            <td class="py-4 px-4 text-white/80">费用</td>
                            <td class="py-4 px-4">
                                <div class="flex items-center justify-center gap-2">
                                    <div class="w-32 h-3 bg-white/10 rounded-full overflow-hidden">
                                        <div class="h-full w-full bg-gradient-to-r from-warm-purple to-violet rounded-full"></div>
                                    </div>
                                    <span class="text-white/60 text-sm">100%</span>
                                </div>
                            </td>
                            <td class="py-4 px-4">
                                <div class="flex items-center justify-center gap-2">
                                    <div class="w-32 h-3 bg-white/10 rounded-full overflow-hidden">
                                        <div class="h-full w-1/5 bg-gradient-to-r from-cool-blue to-cyan rounded-full"></div>
                                    </div>
                                    <span class="text-white/60 text-sm">20%</span>
                                </div>
                            </td>
                        </tr>
                        <!-- 获取难度 -->
                        <tr class="border-b border-white/5">
                            <td class="py-4 px-4 text-white/80">获取难度</td>
                            <td class="py-4 px-4">
                                <div class="flex items-center justify-center gap-2">
                                    <div class="w-32 h-3 bg-white/10 rounded-full overflow-hidden">
                                        <div class="h-full w-full bg-gradient-to-r from-warm-purple to-violet rounded-full"></div>
                                    </div>
                                    <span class="text-white/60 text-sm">100%</span>
                                </div>
                            </td>
                            <td class="py-4 px-4">
                                <div class="flex items-center justify-center gap-2">
                                    <div class="w-32 h-3 bg-white/10 rounded-full overflow-hidden">
                                        <div class="h-full w-1/4 bg-gradient-to-r from-cool-blue to-cyan rounded-full"></div>
                                    </div>
                                    <span class="text-white/60 text-sm">25%</span>
                                </div>
                            </td>
                        </tr>
                        <!-- 社区支持 -->
                        <tr class="border-b border-white/5">
                            <td class="py-4 px-4 text-white/80">社区支持</td>
                            <td class="py-4 px-4">
                                <div class="flex items-center justify-center gap-2">
                                    <div class="w-32 h-3 bg-white/10 rounded-full overflow-hidden">
                                        <div class="h-full w-1/2 bg-gradient-to-r from-warm-purple to-violet rounded-full"></div>
                                    </div>
                                    <span class="text-white/60 text-sm">50%</span>
                                </div>
                            </td>
                            <td class="py-4 px-4">
                                <div class="flex items-center justify-center gap-2">
                                    <div class="w-32 h-3 bg-white/10 rounded-full overflow-hidden">
                                        <div class="h-full w-[95%] bg-gradient-to-r from-cool-blue to-cyan rounded-full"></div>
                                    </div>
                                    <span class="text-white/60 text-sm">95%</span>
                                </div>
                            </td>
                        </tr>
                        <!-- 隐私与安全 -->
                        <tr>
                            <td class="py-4 px-4 text-white/80">隐私与安全</td>
                            <td class="py-4 px-4">
                                <div class="flex items-center justify-center gap-2">
                                    <div class="w-32 h-3 bg-white/10 rounded-full overflow-hidden">
                                        <div class="h-full w-[90%] bg-gradient-to-r from-warm-purple to-violet rounded-full"></div>
                                    </div>
                                    <span class="text-white/60 text-sm">90%</span>
                                </div>
                            </td>
                            <td class="py-4 px-4">
                                <div class="flex items-center justify-center gap-2">
                                    <div class="w-32 h-3 bg-white/10 rounded-full overflow-hidden">
                                        <div class="h-full w-3/5 bg-gradient-to-r from-cool-blue to-cyan rounded-full"></div>
                                    </div>
                                    <span class="text-white/60 text-sm">60%</span>
                                </div>
                            </td>
                        </tr>
                    </tbody>
                </table>
            </div>

            <!-- 图例 -->
            <div class="flex justify-center gap-8 mt-6 text-sm">
                <div class="flex items-center gap-2">
                    <div class="w-4 h-4 rounded bg-gradient-to-r from-warm-purple to-violet"></div>
                    <span class="text-white/60">Trae Solo 表现越好</span>
                </div>
                <div class="flex items-center gap-2">
                    <div class="w-4 h-4 rounded bg-gradient-to-r from-cool-blue to-cyan"></div>
                    <span class="text-white/60">Codex 表现越好</span>
                </div>
            </div>
        </div>
    </section>

    <!-- 第7页：页脚与结论 -->
    <section class="section flex items-center justify-center" id="section-6">
        <div class="container mx-auto px-8 relative z-10">
            <div class="text-center max-w-4xl mx-auto">
                <h2 class="text-4xl md:text-6xl font-black mb-8 text-gradient">
                    你的下一行代码，交给谁？
                </h2>

                <p class="text-xl text-white/70 leading-relaxed mb-12 max-w-3xl mx-auto">
                    <span class="text-warm-purple font-semibold">Trae Solo</span> 为你扫平开发障碍，免费起步零延迟；
                    <span class="text-cyan font-semibold">Codex</span> 等国外工具提供顶尖逻辑，但需承受成本与风险。
                    <br class="hidden md:block">
                    选择始于需求，但未来属于整个 AI Agent 生态。
                </p>

                <!-- 按钮组 -->
                <div class="flex flex-col sm:flex-row gap-6 justify-center mb-16">
                    <button class="btn-gradient px-10 py-4 rounded-xl font-semibold text-lg glass-hover transition-all duration-300 relative overflow-hidden">
                        <span class="relative z-10">免费试用 Trae Solo</span>
                    </button>
                    <button class="px-10 py-4 rounded-xl font-semibold text-lg glass-hover transition-all duration-300" style="background: linear-gradient(135deg, rgba(34, 211, 238, 0.2) 0%, rgba(14, 165, 233, 0.2) 100%); border: 1px solid rgba(34, 211, 238, 0.3);">
                        <span class="text-cyan">了解国外替代方案</span>
                    </button>
                </div>

                <!-- 社区头像光点 -->
                <div class="flex justify-center gap-4 mb-8">
                    <div class="w-10 h-10 rounded-full bg-gradient-to-br from-warm-purple to-violet animate-breath"></div>
                    <div class="w-10 h-10 rounded-full bg-gradient-to-br from-cool-blue to-cyan animate-breath" style="animation-delay: 0.5s;"></div>
                    <div class="w-10 h-10 rounded-full bg-gradient-to-br from-pink-500 to-rose-500 animate-breath" style="animation-delay: 1s;"></div>
                    <div class="w-10 h-10 rounded-full bg-gradient-to-br from-amber-500 to-orange-500 animate-breath" style="animation-delay: 1.5s;"></div>
                    <div class="w-10 h-10 rounded-full bg-gradient-to-br from-emerald-500 to-teal-500 animate-breath" style="animation-delay: 2s;"></div>
                    <div class="w-8 h-8 rounded-full bg-white/20 flex items-center justify-center text-white/60 text-sm">
                        +99
                    </div>
                </div>

                <!-- 评测博客卡片 -->
                <div class="flex flex-wrap justify-center gap-4 mb-12">
                    <div class="glass rounded-lg px-4 py-2 text-sm text-white/60 glass-hover cursor-pointer">
                        📝 2026 AI Agent 深度评测
                    </div>
                    <div class="glass rounded-lg px-4 py-2 text-sm text-white/60 glass-hover cursor-pointer">
                        🔬 大模型能力基准测试
                    </div>
                    <div class="glass rounded-lg px-4 py-2 text-sm text-white/60 glass-hover cursor-pointer">
                        💡 开发者最佳实践指南
                    </div>
                </div>

                <!-- 页脚渐变线 -->
                <div class="h-1 w-full max-w-2xl mx-auto rounded-full bg-gradient-to-r from-warm-purple via-violet to-cyan mb-8"></div>

                <!-- 版权信息 -->
                <p class="text-white/40 text-sm">
                    © 2026 AI Agent 对比研究 · 数据仅供参考 · 选择适合你的工具
                </p>
            </div>
        </div>
    </section>

    <script>
        // 生成星空背景
        function createStars() {
            const container = document.getElementById('stars-container');
            const starCount = 200;
            
            for (let i = 0; i < starCount; i++) {
                const star = document.createElement('div');
                star.className = 'star';
                star.style.left = Math.random() * 100 + '%';
                star.style.top = Math.random() * 100 + '%';
                star.style.width = Math.random() * 2 + 1 + 'px';
                star.style.height = star.style.width;
                star.style.opacity = Math.random() * 0.8 + 0.2;
                star.style.animation = `breath ${Math.random() * 4 + 2}s ease-in-out infinite`;
                star.style.animationDelay = Math.random() * 2 + 's';
                container.appendChild(star);
            }

            // 流星
            for (let i = 0; i < 5; i++) {
                setTimeout(() => {
                    createMeteor();
                    setInterval(createMeteor, 8000 + Math.random() * 5000);
                }, i * 3000);
            }
        }

        function createMeteor() {
            const container = document.getElementById('stars-container');
            const meteor = document.createElement('div');
            meteor.style.position = 'absolute';
            meteor.style.width = '2px';
            meteor.style.height = '80px';
            meteor.style.background = 'linear-gradient(to bottom, rgba(255,255,255,0.8), transparent)';
            meteor.style.left = Math.random() * 100 + 20 + '%';
            meteor.style.top = '-100px';
            meteor.style.transform = 'rotate(45deg)';
            meteor.style.animation = `meteor ${Math.random() * 2 + 1}s linear forwards`;
            container.appendChild(meteor);
            
            setTimeout(() => meteor.remove(), 3000);
        }

        // 生成暖紫色光粒子
        function createWarmParticles() {
            const container = document.getElementById('warm-particles');
            if (!container) return;
            
            for (let i = 0; i < 30; i++) {
                const particle = document.createElement('div');
                particle.style.position = 'absolute';
                particle.style.width = Math.random() * 6 + 2 + 'px';
                particle.style.height = particle.style.width;
                particle.style.background = 'radial-gradient(circle, rgba(139, 92, 246, 0.6), transparent)';
                particle.style.borderRadius = '50%';
                particle.style.left = Math.random() * 100 + '%';
                particle.style.animation = `particleUp ${Math.random() * 10 + 8}s ease-in-out infinite`;
                particle.style.animationDelay = Math.random() * 5 + 's';
                container.appendChild(particle);
            }
        }

        // 生成暗红色粒子
        function createRedParticles() {
            const container = document.getElementById('red-particles');
            if (!container) return;
            
            for (let i = 0; i < 30; i++) {
                const particle = document.createElement('div');
                particle.style.position = 'absolute';
                particle.style.width = Math.random() * 6 + 2 + 'px';
                particle.style.height = particle.style.width;
                particle.style.background = 'radial-gradient(circle, rgba(239, 68, 68, 0.4), transparent)';
                particle.style.borderRadius = '50%';
                particle.style.left = Math.random() * 100 + '%';
                particle.style.animation = `particleDown ${Math.random() * 10 + 8}s ease-in-out infinite`;
                particle.style.animationDelay = Math.random() * 5 + 's';
                container.appendChild(particle);
            }
        }

        // 简陋界面像素化抖动效果
        function setupPoorUIEffect() {
            const card = document.getElementById('poor-quality-card');
            const overlay = document.getElementById('pixel-overlay');
            const ui = document.getElementById('poor-ui');
            
            if (!card || !overlay || !ui) return;
            
            card.addEventListener('mouseenter', () => {
                overlay.style.opacity = '1';
                ui.style.filter = 'contrast(1.1)';
            });
            
            card.addEventListener('mouseleave', () => {
                overlay.style.opacity = '0';
                ui.style.filter = 'none';
            });
        }

        // 导航点点击滚动
        function setupNavigation() {
            const dots = document.querySelectorAll('.nav-dot');
            const sections = document.querySelectorAll('.section');
            
            dots.forEach((dot, index) => {
                dot.addEventListener('click', () => {
                    sections[index].scrollIntoView({ behavior: 'smooth' });
                });
            });

            // 滚动时更新导航点状态
            const observer = new IntersectionObserver((entries) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting) {
                        const index = parseInt(entry.target.id.replace('section-', ''));
                        dots.forEach((d, i) => {
                            d.style.background = i === index ? 'rgba(74, 144, 226, 0.8)' : 'rgba(255, 255, 255, 0.3)';
                            d.style.transform = i === index ? 'scale(1.3)' : 'scale(1)';
                        });
                    }
                });
            }, { threshold: 0.5 });

            sections.forEach(section => observer.observe(section));
        }

        // 视差滚动效果
        function setupParallax() {
            window.addEventListener('scroll', () => {
                const scrolled = window.pageYOffset;
                const nebulas = document.querySelectorAll('.nebula');
                
                nebulas.forEach((nebula, index) => {
                    const speed = 0.1 + index * 0.05;
                    nebula.style.transform = `translateY(${scrolled * speed}px)`;
                });
            });
        }

        // 国外劣势卡片悬停效果
        function setupDisadvantageCards() {
            const cards = ['card-cost', 'card-ban', 'card-access'];
            
            cards.forEach(cardId => {
                const card = document.getElementById(cardId);
                if (!card) return;
                
                card.addEventListener('mouseenter', () => {
                    const icon = card.querySelector('svg');
                    if (icon) {
                        icon.style.filter = 'drop-shadow(0 0 8px rgba(239, 68, 68, 0.6))';
                    }
                });
                
                card.addEventListener('mouseleave', () => {
                    const icon = card.querySelector('svg');
                    if (icon) {
                        icon.style.filter = 'none';
                    }
                });
            });
        }

        // 初始化
        document.addEventListener('DOMContentLoaded', () => {
            createStars();
            createWarmParticles();
            createRedParticles();
            setupPoorUIEffect();
            setupNavigation();
            setupParallax();
            setupDisadvantageCards();
            
            // 初始化第一个导航点
            document.querySelector('.nav-dot').style.background = 'rgba(74, 144, 226, 0.8)';
            document.querySelector('.nav-dot').style.transform = 'scale(1.3)';
        });

        // 平滑滚动行为
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior: 'smooth'
                });
            });
        });
    </script>

</body></html>
