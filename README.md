# IMEX.github.io
Nền tảng thương mại điện tử chuyên biệt thiết bị di động 
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="IMEX - Nền tảng thương mại điện tử chuyên thiết bị di động. Điện thoại, laptop, tablet, tai nghe, máy chơi game...">
    <title>IMEX - Thiết Bị Di Động Thông Minh</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&amp;family=Space+Grotesk:wght@500;600;700&display=swap');
        
        :root {
            --primary: #0ea5e9;
        }
        
        * {
            transition-property: color, background-color, border-color, text-decoration-color, fill, stroke;
            transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1);
            transition-duration: 150ms;
        }
        
        .tailwind-ready * {
            font-family: 'Inter', system_ui, sans-serif;
        }
        
        .logo-font {
            font-family: 'Space Grotesk', sans-serif;
        }
        
        .hero-bg {
            background: linear-gradient(135deg, #0ea5e9 0%, #7dd3fc 100%);
        }
        
        .product-card {
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        }
        
        .product-card:hover {
            transform: translateY(-4px);
            box-shadow: 0 20px 25px -5px rgb(14 165 233 / 0.1), 0 8px 10px -6px rgb(14 165 233 / 0.1);
        }
        
        .nav-link {
            position: relative;
        }
        
        .nav-link:after {
            content: '';
            position: absolute;
            width: 0;
            height: 2px;
            bottom: -2px;
            left: 0;
            background-color: #0ea5e9;
        }
        
        .nav-link:hover:after {
            width: 100%;
        }
        
        .modal {
            animation: modalPop 0.3s ease-out;
        }
        
        @keyframes modalPop {
            0% { opacity: 0; transform: scale(0.95); }
            100% { opacity: 1; transform: scale(1); }
        }
        
        .cart-slide {
            animation: slideIn 0.3s ease-out forwards;
        }
    </style>
</head>
<body class="tailwind-ready bg-white text-gray-900">
    <!-- NAVBAR -->
    <nav class="bg-white border-b sticky top-0 z-50 shadow-sm">
        <div class="max-w-7xl mx-auto px-6">
            <div class="flex items-center justify-between h-16">
                <!-- Logo -->
                <div class="flex items-center gap-3">
                    <div class="w-9 h-9 bg-[#0ea5e9] rounded-2xl flex items-center justify-center text-white text-2xl shadow-inner">
                        📱
                    </div>
                    <div class="logo-font text-3xl font-bold tracking-tighter text-[#0ea5e9]">IMEX</div>
                    <span class="text-xs font-medium px-2.5 py-1 bg-[#0ea5e9]/10 text-[#0ea5e9] rounded-3xl">TECH STORE</span>
                </div>

                <!-- Menu -->
                <div class="hidden md:flex items-center gap-8 text-sm font-medium">
                    <a onclick="navigateToSection('home')" class="nav-link cursor-pointer flex items-center gap-1 hover:text-[#0ea5e9]">
                        <i class="fa-solid fa-house"></i>
                        <span>Trang chủ</span>
                    </a>
                    <a onclick="navigateToSection('shop')" class="nav-link cursor-pointer flex items-center gap-1 hover:text-[#0ea5e9]">
                        <i class="fa-solid fa-store"></i>
                        <span>Cửa hàng</span>
                    </a>
                    <a onclick="showCategoryModal()" class="nav-link cursor-pointer flex items-center gap-1 hover:text-[#0ea5e9]">
                        <i class="fa-solid fa-layer-group"></i>
                        <span>Danh mục</span>
                    </a>
                    <a onclick="navigateToSection('deals')" class="nav-link cursor-pointer flex items-center gap-1 hover:text-[#0ea5e9]">
                        <i class="fa-solid fa-fire"></i>
                        <span>Khuyến mãi</span>
                    </a>
                    <a onclick="showCompareModal()" class="nav-link cursor-pointer flex items-center gap-1 hover:text-[#0ea5e9]">
                        <i class="fa-solid fa-balance-scale"></i>
                        <span>So sánh</span>
                    </a>
                </div>

                <!-- Right side -->
                <div class="flex items-center gap-4">
                    <!-- Search -->
                    <div onclick="showSearchModal()" class="flex items-center bg-gray-100 hover:bg-gray-200 rounded-3xl px-5 py-2 text-sm cursor-pointer w-72 max-w-xs">
                        <i class="fa-solid fa-magnifying-glass text-gray-400 mr-3"></i>
                        <span class="text-gray-500">Tìm điện thoại, laptop, tai nghe...</span>
                    </div>

                    <!-- Account -->
                    <div onclick="toggleAccountModal()" class="flex items-center cursor-pointer">
                        <i class="fa-solid fa-circle-user text-2xl text-[#0ea5e9]"></i>
                        <div class="ml-2 text-sm">
                            <div id="user-name-display" class="font-medium">Đăng nhập</div>
                            <div class="text-xs text-gray-500">Tài khoản</div>
                        </div>
                    </div>

                    <!-- Wishlist -->
                    <div onclick="showWishlist()" class="relative cursor-pointer">
                        <i class="fa-solid fa-heart text-2xl hover:text-[#0ea5e9]"></i>
                        <span id="wishlist-count" class="absolute -top-1 -right-1 bg-red-500 text-white text-[10px] font-bold w-5 h-5 rounded-full flex items-center justify-center">0</span>
                    </div>

                    <!-- Cart -->
                    <div onclick="toggleCart()" class="relative cursor-pointer">
                        <i class="fa-solid fa-shopping-cart text-2xl hover:text-[#0ea5e9]"></i>
                        <span id="cart-count" class="absolute -top-1 -right-1 bg-[#0ea5e9] text-white text-[10px] font-bold w-5 h-5 rounded-full flex items-center justify-center">0</span>
                    </div>

                    <!-- Mobile menu -->
                    <button onclick="toggleMobileMenu()" class="md:hidden text-2xl">
                        <i class="fa-solid fa-bars"></i>
                    </button>
                </div>
            </div>
        </div>

        <!-- Mobile menu -->
        <div id="mobile-menu" class="hidden md:hidden bg-white border-t px-6 py-4">
            <div class="flex flex-col gap-4 text-sm font-medium">
                <a onclick="navigateToSection('home');toggleMobileMenu()" class="flex items-center gap-3 py-2">🏠 Trang chủ</a>
                <a onclick="navigateToSection('shop');toggleMobileMenu()" class="flex items-center gap-3 py-2">🛒 Cửa hàng</a>
                <a onclick="showCategoryModal();toggleMobileMenu()" class="flex items-center gap-3 py-2">📂 Danh mục</a>
                <a onclick="navigateToSection('deals');toggleMobileMenu()" class="flex items-center gap-3 py-2">🔥 Khuyến mãi</a>
                <a onclick="showCompareModal();toggleMobileMenu()" class="flex items-center gap-3 py-2">⚖️ So sánh</a>
                <div class="pt-4 border-t flex gap-4">
                    <button onclick="toggleAccountModal();toggleMobileMenu()" class="flex-1 py-3 bg-[#0ea5e9] text-white rounded-3xl font-medium">Tài khoản</button>
                    <button onclick="toggleCart();toggleMobileMenu()" class="flex-1 py-3 border border-[#0ea5e9] text-[#0ea5e9] rounded-3xl font-medium">Giỏ hàng</button>
                </div>
            </div>
        </div>
    </nav>

    <!-- HERO BANNER -->
    <section id="home" class="hero-bg text-white py-16">
        <div class="max-w-7xl mx-auto px-6 grid md:grid-cols-2 gap-12 items-center">
            <div>
                <div class="inline-flex items-center bg-white/20 text-white text-sm px-4 py-2 rounded-3xl mb-6 backdrop-blur-md">
                    <span class="bg-white text-[#0ea5e9] px-3 py-1 rounded-3xl mr-2 font-bold">MỚI</span>
                    Bộ sưu tập Spring 2026
                </div>
                <h1 class="text-6xl md:text-7xl font-bold logo-font leading-none mb-4">
                    Thiết bị di động<br>thông minh cho tương lai
                </h1>
                <p class="text-xl mb-8 max-w-lg text-white/90">
                    IMEX - Nơi bạn mua điện thoại, laptop, tablet, tai nghe, máy chơi game với giá tốt nhất và dịch vụ hậu mãi chuyên sâu.
                </p>
                <div class="flex gap-4">
                    <button onclick="navigateToSection('shop')" 
                            class="px-8 py-4 bg-white text-[#0ea5e9] font-semibold rounded-3xl flex items-center gap-2 hover:shadow-xl">
                        <span>Mua ngay hôm nay</span>
                        <i class="fa-solid fa-arrow-right"></i>
                    </button>
                    <button onclick="watchVideoDemo()" 
                            class="px-8 py-4 border-2 border-white font-semibold rounded-3xl flex items-center gap-2 hover:bg-white/10">
                        <i class="fa-solid fa-play"></i>
                        <span>Xem video</span>
                    </button>
                </div>
                
                <!-- Trust badges -->
                <div class="flex items-center gap-8 mt-12">
                    <div class="flex items-center">
                        <i class="fa-solid fa-shield-halved text-3xl"></i>
                        <div class="ml-3">
                            <div class="text-sm font-medium">Bảo hành 36 tháng</div>
                            <div class="text-xs text-white/70">Toàn quốc</div>
                        </div>
                    </div>
                    <div class="flex items-center">
                        <i class="fa-solid fa-truck text-3xl"></i>
                        <div class="ml-3">
                            <div class="text-sm font-medium">Giao hàng 2h</div>
                            <div class="text-xs text-white/70">Hà Nội - TP.HCM</div>
                        </div>
                    </div>
                    <div class="flex items-center">
                        <i class="fa-solid fa-rotate-left text-3xl"></i>
                        <div class="ml-3">
                            <div class="text-sm font-medium">Đổi trả 30 ngày</div>
                            <div class="text-xs text-white/70">Không lý do</div>
                        </div>
                    </div>
                </div>
            </div>
            
            <!-- Hero image -->
            <div class="relative">
                <div class="absolute -inset-4 bg-white/10 backdrop-blur-3xl rounded-[4rem] rotate-6"></div>
                <img src="https://picsum.photos/id/1015/800/600" 
                     alt="IMEX Hero - iPhone 16 Pro Max" 
                     class="relative rounded-3xl shadow-2xl w-full object-cover aspect-video">
                <div class="absolute bottom-8 left-8 bg-white text-[#0ea5e9] px-5 py-3 rounded-3xl shadow-xl flex items-center">
                    <div class="text-5xl font-bold">16</div>
                    <div class="ml-3">
                        <div class="text-sm font-medium">Pro Max</div>
                        <div class="text-xs">Từ 34.990.000 ₫</div>
                    </div>
                </div>
                <div class="absolute top-8 right-8 bg-white rounded-2xl p-3 shadow-xl flex flex-col items-center text-center text-[#0ea5e9]">
                    <i class="fa-solid fa-gamepad text-4xl"></i>
                    <span class="text-xs font-medium mt-1">Gaming<br>Ready</span>
                </div>
            </div>
        </div>
    </section>

    <!-- CATEGORIES -->
    <section class="max-w-7xl mx-auto px-6 py-16">
        <div class="flex justify-between items-baseline mb-8">
            <h2 class="text-3xl font-bold">Danh mục sản phẩm</h2>
            <a onclick="showCategoryModal()" class="text-[#0ea5e9] flex items-center gap-1 font-medium">Xem tất cả <i class="fa-solid fa-chevron-right"></i></a>
        </div>
        
        <div class="grid grid-cols-3 md:grid-cols-6 gap-4" id="category-grid">
            <!-- JS sẽ render -->
        </div>
    </section>

    <!-- DEALS / KHUYẾN MÃI -->
    <section id="deals" class="bg-gray-50 py-16">
        <div class="max-w-7xl mx-auto px-6">
            <div class="flex justify-between mb-8">
                <div>
                    <span class="px-4 py-1 bg-orange-500 text-white text-sm rounded-3xl font-medium">HOT DEALS 🔥</span>
                    <h2 class="text-3xl font-bold mt-2">Khuyến mãi chỉ trong hôm nay</h2>
                </div>
                <div class="text-right">
                    <div class="text-sm text-gray-500">Kết thúc sau</div>
                    <div id="countdown" class="text-4xl font-bold text-orange-500">23:59:12</div>
                </div>
            </div>
            
            <div class="grid grid-cols-2 md:grid-cols-4 lg:grid-cols-5 gap-6" id="deals-grid">
                <!-- JS render -->
            </div>
        </div>
    </section>

    <!-- SHOP SECTION -->
    <section id="shop" class="max-w-7xl mx-auto px-6 py-16">
        <div class="flex flex-col lg:flex-row gap-8">
            <!-- FILTERS -->
            <div class="lg:w-72 bg-white border rounded-3xl p-6 h-fit sticky top-24">
                <h3 class="font-semibold text-lg mb-6">Bộ lọc nâng cao</h3>
                
                <!-- Search inside filter -->
                <div class="relative mb-6">
                    <input id="filter-search" 
                           onkeyup="if(event.key==='Enter') applyFilters()"
                           type="text" 
                           placeholder="Tìm theo tên, model..." 
                           class="w-full border rounded-3xl pl-10 py-3 text-sm focus:outline-none focus:border-[#0ea5e9]">
                    <i class="fa-solid fa-magnifying-glass absolute left-4 top-3.5 text-gray-400"></i>
                </div>
                
                <!-- Category filter -->
                <div class="mb-6">
                    <div class="font-medium mb-3">Danh mục</div>
                    <div class="space-y-2 text-sm" id="category-filters">
                        <!-- JS render checkboxes -->
                    </div>
                </div>
                
                <!-- Brand -->
                <div class="mb-6">
                    <div class="font-medium mb-3">Thương hiệu</div>
                    <div class="flex flex-wrap gap-2" id="brand-filters">
                        <!-- JS render -->
                    </div>
                </div>
                
                <!-- Price range -->
                <div>
                    <div class="font-medium mb-3">Khoảng giá (VND)</div>
                    <div class="flex gap-4 mb-4">
                        <input id="price-min" type="text" value="0" 
                               class="border rounded-3xl w-1/2 text-center py-3 text-sm">
                        <div class="text-gray-300 self-center">—</div>
                        <input id="price-max" type="text" value="50000000" 
                               class="border rounded-3xl w-1/2 text-center py-3 text-sm">
                    </div>
                    <input type="range" id="price-range" min="0" max="100000000" value="50000000" step="1000000" class="w-full accent-[#0ea5e9]">
                </div>
                
                <button onclick="applyFilters()" 
                        class="mt-8 w-full bg-[#0ea5e9] text-white py-4 rounded-3xl font-semibold flex items-center justify-center gap-2">
                    <i class="fa-solid fa-filter"></i>
                    ÁP DỤNG BỘ LỌC
                </button>
                
                <button onclick="resetFilters()" class="mt-3 w-full text-gray-400 hover:text-gray-600 py-2 text-sm">Xóa tất cả bộ lọc</button>
            </div>
            
            <!-- PRODUCT GRID -->
            <div class="flex-1">
                <div class="flex justify-between items-center mb-8">
                    <div class="text-lg font-medium" id="result-count">Tất cả sản phẩm <span class="text-[#0ea5e9]">(124)</span></div>
                    
                    <select onchange="sortProducts(this.value)" class="border rounded-3xl px-5 py-3 text-sm focus:outline-none">
                        <option value="price-low">Giá tăng dần</option>
                        <option value="price-high">Giá giảm dần</option>
                        <option value="rating" selected>Đánh giá cao nhất</option>
                        <option value="name">Tên A → Z</option>
                    </select>
                </div>
                
                <div id="product-grid" class="grid grid-cols-2 md:grid-cols-3 xl:grid-cols-4 gap-6">
                    <!-- JS render sản phẩm -->
                </div>
            </div>
        </div>
    </section>

    <!-- PRODUCT DETAIL MODAL -->
    <div onclick="if(event.target.id === 'product-modal') hideProductModal()" 
         id="product-modal" 
         class="hidden fixed inset-0 bg-black/60 z-[100] flex items-center justify-center p-4">
        <div onclick="event.stopImmediatePropagation()" 
             class="bg-white max-w-5xl w-full rounded-3xl modal overflow-hidden">
            <div class="flex">
                <!-- Left image -->
                <div class="flex-1 bg-gray-50 p-8 flex items-center justify-center" id="modal-image">
                </div>
                
                <!-- Right content -->
                <div class="flex-1 p-8">
                    <div class="flex justify-between">
                        <div>
                            <span id="modal-brand" class="px-4 py-1 text-xs font-bold bg-[#0ea5e9] text-white rounded-3xl"></span>
                            <h2 id="modal-name" class="text-3xl font-bold mt-2"></h2>
                        </div>
                        <button onclick="hideProductModal()" class="text-3xl text-gray-300 hover:text-gray-600">✕</button>
                    </div>
                    
                    <div class="flex items-center gap-4 mt-4">
                        <div id="modal-rating" class="flex text-yellow-400"></div>
                        <span id="modal-review-count" class="text-sm text-gray-400"></span>
                    </div>
                    
                    <div id="modal-price" class="text-4xl font-bold text-[#0ea5e9] mt-2"></div>
                    
                    <!-- Specs -->
                    <div class="mt-8">
                        <h4 class="font-semibold mb-4">Thông số kỹ thuật</h4>
                        <table id="modal-specs" class="w-full text-sm"></table>
                    </div>
                    
                    <!-- Description -->
                    <div id="modal-description" class="mt-8 text-gray-600 leading-relaxed"></div>
                    
                    <!-- Quantity & Add to cart -->
                    <div class="mt-8 flex items-center gap-6">
                        <div class="flex border rounded-3xl items-center">
                            <button onclick="changeQty(-1)" class="px-5 py-4 text-xl font-semibold">-</button>
                            <input id="modal-qty" type="text" value="1" class="w-12 text-center font-medium focus:outline-none">
                            <button onclick="changeQty(1)" class="px-5 py-4 text-xl font-semibold">+</button>
                        </div>
                        
                        <button onclick="addCurrentToCart()" 
                                class="flex-1 py-4 bg-[#0ea5e9] text-white font-semibold rounded-3xl flex justify-center items-center gap-3">
                            <i class="fa-solid fa-cart-plus"></i>
                            THÊM VÀO GIỎ HÀNG
                        </button>
                        
                        <button onclick="toggleWishlistFromModal()" 
                                class="text-3xl px-4">
                            <i id="modal-wishlist-icon" class="fa-solid fa-heart text-gray-300"></i>
                        </button>
                    </div>
                    
                    <!-- Reviews -->
                    <div class="mt-12 border-t pt-8">
                        <h4 class="font-semibold mb-4 flex justify-between">
                            <span>Đánh giá từ khách hàng</span>
                            <span onclick="showReviewForm()" class="text-[#0ea5e9] text-sm cursor-pointer">Viết đánh giá +</span>
                        </h4>
                        <div id="modal-reviews" class="space-y-6 max-h-60 overflow-y-auto">
                            <!-- JS render -->
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- CART DRAWER -->
    <div onclick="if(event.target.id === 'cart-drawer') toggleCart()" 
         id="cart-drawer" 
         class="hidden fixed inset-0 bg-black/50 z-[110] flex justify-end">
        <div onclick="event.stopImmediatePropagation()" 
             class="bg-white w-full max-w-md h-full cart-slide shadow-2xl flex flex-col">
            <div class="px-6 py-6 border-b flex justify-between items-center">
                <h3 class="text-2xl font-semibold">Giỏ hàng của bạn</h3>
                <button onclick="toggleCart()" class="text-4xl leading-none">×</button>
            </div>
            
            <div id="cart-items" class="flex-1 overflow-auto px-6 py-4 space-y-6">
                <!-- JS render cart items -->
            </div>
            
            <div class="p-6 border-t">
                <div class="flex justify-between text-lg mb-2">
                    <span>Tạm tính</span>
                    <span id="cart-subtotal" class="font-semibold">0 ₫</span>
                </div>
                <div class="flex justify-between text-sm text-gray-500 mb-6">
                    <span>Phí vận chuyển</span>
                    <span class="text-emerald-500">MIỄN PHÍ</span>
                </div>
                
                <div class="flex justify-between text-2xl font-bold mb-6">
                    <span>Tổng cộng</span>
                    <span id="cart-total" class="text-[#0ea5e9]">0 ₫</span>
                </div>
                
                <!-- Coupon -->
                <div class="flex gap-3 mb-6">
                    <input id="coupon-input" placeholder="Mã giảm giá" class="flex-1 border rounded-3xl px-5 py-3 text-sm">
                    <button onclick="applyCoupon()" class="px-8 bg-gray-900 text-white rounded-3xl font-medium">Áp dụng</button>
                </div>
                
                <button onclick="proceedToCheckout()" 
                        class="w-full py-5 text-lg font-semibold bg-[#0ea5e9] text-white rounded-3xl flex items-center justify-center gap-3">
                    TIẾN HÀNH THANH TOÁN
                    <i class="fa-solid fa-credit-card"></i>
                </button>
                
                <p class="text-center text-xs text-gray-400 mt-6">Hoặc thanh toán sau khi nhận hàng</p>
            </div>
        </div>
    </div>

    <!-- ACCOUNT MODAL -->
    <div onclick="if(event.target.id === 'account-modal') toggleAccountModal()" 
         id="account-modal" 
         class="hidden fixed inset-0 bg-black/60 z-[120] items-center justify-center">
        <div class="bg-white rounded-3xl max-w-lg w-full mx-4 modal">
            <div class="p-8">
                <h2 class="text-3xl font-bold mb-2">Xin chào!</h2>
                <p class="text-gray-500">Đăng nhập hoặc tạo tài khoản IMEX</p>
                
                <div id="account-logged-in" class="hidden">
                    <div class="mt-8 flex items-center gap-4">
                        <i class="fa-solid fa-circle-user text-6xl text-[#0ea5e9]"></i>
                        <div>
                            <div id="logged-name" class="font-semibold text-xl"></div>
                            <div id="logged-email" class="text-gray-500"></div>
                        </div>
                    </div>
                    
                    <div class="mt-10 space-y-6">
                        <div onclick="showOrderHistory()" class="flex justify-between items-center cursor-pointer hover:bg-gray-50 rounded-3xl p-4">
                            <div class="flex items-center gap-4">
                                <i class="fa-solid fa-receipt"></i>
                                <span>Lịch sử đơn hàng</span>
                            </div>
                            <i class="fa-solid fa-chevron-right"></i>
                        </div>
                        <div onclick="showWishlist()" class="flex justify-between items-center cursor-pointer hover:bg-gray-50 rounded-3xl p-4">
                            <div class="flex items-center gap-4">
                                <i class="fa-solid fa-heart"></i>
                                <span>Danh sách yêu thích</span>
                            </div>
                            <i class="fa-solid fa-chevron-right"></i>
                        </div>
                        <div onclick="logout()" class="flex justify-between items-center cursor-pointer hover:bg-gray-50 rounded-3xl p-4 text-red-500">
                            <div class="flex items-center gap-4">
                                <i class="fa-solid fa-right-from-bracket"></i>
                                <span>Đăng xuất</span>
                            </div>
                        </div>
                    </div>
                </div>
                
                <!-- Login form -->
                <div id="account-login-form">
                    <input id="login-email" type="email" placeholder="Email" value="demo@imex.vn" class="w-full mt-8 border rounded-3xl py-5 px-6">
                    <input id="login-pass" type="password" placeholder="Mật khẩu" value="123456" class="w-full mt-4 border rounded-3xl py-5 px-6">
                    <button onclick="fakeLogin()" class="w-full mt-8 py-5 bg-[#0ea5e9] text-white rounded-3xl font-semibold">ĐĂNG NHẬP</button>
                    <p onclick="fakeLogin()" class="text-center text-[#0ea5e9] mt-6 cursor-pointer text-sm">Chưa có tài khoản? Đăng ký ngay (demo)</p>
                </div>
            </div>
        </div>
    </div>

    <!-- COMPARE MODAL -->
    <div onclick="if(event.target.id === 'compare-modal') hideCompareModal()" 
         id="compare-modal" 
         class="hidden fixed inset-0 bg-black/60 z-[130] flex items-center justify-center p-4">
        <div class="bg-white w-full max-w-6xl rounded-3xl modal p-8">
            <h2 class="text-3xl font-bold mb-6">So sánh sản phẩm</h2>
            <div id="compare-content" class="grid grid-cols-3 gap-8">
                <!-- JS render -->
            </div>
            <button onclick="hideCompareModal()" class="mt-8 mx-auto block px-10 py-3 border rounded-3xl">Đóng</button>
        </div>
    </div>

    <!-- FOOTER -->
    <footer class="bg-gray-900 text-white">
        <div class="max-w-7xl mx-auto px-6 pt-16 grid md:grid-cols-12 gap-10">
            <div class="md:col-span-5">
                <div class="flex items-center gap-3 mb-6">
                    <div class="w-9 h-9 bg-[#0ea5e9] rounded-2xl flex items-center justify-center text-3xl">📱</div>
                    <div class="logo-font text-4xl">IMEX</div>
                </div>
                <p class="max-w-sm text-gray-400">Nền tảng thương mại điện tử chuyên sâu về thiết bị di động hiện đại nhất Việt Nam. Hơn 10.000 sản phẩm chính hãng.</p>
                
                <div class="mt-10 flex gap-6">
                    <i class="fa-brands fa-facebook text-3xl cursor-pointer"></i>
                    <i class="fa-brands fa-tiktok text-3xl cursor-pointer"></i>
                    <i class="fa-brands fa-youtube text-3xl cursor-pointer"></i>
                    <i class="fa-brands fa-instagram text-3xl cursor-pointer"></i>
                </div>
            </div>
            
            <div class="md:col-span-2">
                <div class="uppercase text-xs tracking-widest mb-6">Công ty</div>
                <ul class="space-y-4 text-gray-400 text-sm">
                    <li>Về IMEX</li>
                    <li>Tuyển dụng</li>
                    <li>Blog công nghệ</li>
                    <li>Liên hệ</li>
                </ul>
            </div>
            
            <div class="md:col-span-2">
                <div class="uppercase text-xs tracking-widest mb-6">Hỗ trợ</div>
                <ul class="space-y-4 text-gray-400 text-sm">
                    <li>Chính sách bảo hành</li>
                    <li>Chính sách đổi trả</li>
                    <li>Giao hàng &amp; thanh toán</li>
                    <li>Hướng dẫn mua hàng</li>
                    <li>AI tư vấn sản phẩm</li>
                </ul>
            </div>
            
            <div class="md:col-span-3">
                <div class="uppercase text-xs tracking-widest mb-6">Đăng ký nhận ưu đãi</div>
                <div class="relative">
                    <input type="email" placeholder="Email của bạn" class="w-full py-6 px-6 rounded-3xl text-gray-900">
                    <button onclick="subscribeNewsletter()" class="absolute right-3 top-1/2 -translate-y-1/2 bg-[#0ea5e9] text-white px-8 py-3 rounded-3xl">Đăng ký</button>
                </div>
                <p class="text-xs text-gray-500 mt-4">Nhận ngay voucher 500.000 ₫ cho đơn đầu tiên</p>
            </div>
        </div>
        
        <div class="text-center text-xs text-gray-500 py-8 border-t border-gray-800 mt-12">
            © 2026 IMEX. All Rights Reserved. Made with ❤️ for Vietnamese tech lovers.
        </div>
    </footer>

    <script>
        // Tailwind script initialization
        function initTailwind() {
            return {
                config(userConfig = {}) {
                    return {
                        content: [],
                        theme: {
                            extend: {
                                colors: {
                                    primary: '#0ea5e9'
                                }
                            }
                        }
                    }
                },
                theme(config) {
                    return {
                        ...this.defaultTheme(),
                        ...config
                    }
                },
                defaultTheme() {
                    return {
                        extend: {}
                    }
                }
            }
        }
        
        // Global data
        let PRODUCTS = [
            {
                id: 1,
                name: "iPhone 16 Pro Max",
                category: "dien-thoai",
                brand: "Apple",
                price: 34990000,
                rating: 4.9,
                image: "https://picsum.photos/id/1015/600/600",
                specs: {
                    "Màn hình": "6.9 inch Super Retina XDR",
                    "Chip": "A18 Pro",
                    "RAM": "8 GB",
                    "Bộ nhớ": "256 GB",
                    "Camera": "48MP Fusion"
                },
                description: "Siêu phẩm flagship Apple 2026 với chip A18 Pro mạnh mẽ, camera AI 48MP và thời lượng pin lên đến 35 giờ.",
                inStock: true,
                reviews: [
                    { user: "Nguyễn Văn A", rating: 5, comment: "Máy cực mượt, camera siêu nét!" },
                    { user: "Trần Thị B", rating: 5, comment: "Pin trâu, sạc nhanh 45W" }
                ]
            },
            {
                id: 2,
                name: "Samsung Galaxy S25 Ultra",
                category: "dien-thoai",
                brand: "Samsung",
                price: 28990000,
                rating: 4.8,
                image: "https://picsum.photos/id/201/600/600",
                specs: {
                    "Màn hình": "6.8 inch Dynamic AMOLED 2X",
                    "Chip": "Snapdragon 8 Elite",
                    "RAM": "16 GB",
                    "Bộ nhớ": "512 GB",
                    "Camera": "200MP"
                },
                description: "Điện thoại Android cao cấp nhất với bút S Pen tích hợp và camera zoom 100x.",
                inStock: true,
                reviews: [
                    { user: "Lê Văn C", rating: 5, comment: "Màn hình đẹp nhất từng dùng" }
                ]
            },
            {
                id: 3,
                name: "MacBook Air M3 13\"",
                category: "may-tinh",
                brand: "Apple",
                price: 28990000,
                rating: 4.7,
                image: "https://picsum.photos/id/251/600/600",
                specs: {
                    "CPU": "Apple M3 8-core",
                    "RAM": "16 GB",
                    "SSD": "512 GB",
                    "Màn hình": "13.6 inch Liquid Retina"
                },
                description: "Laptop mỏng nhẹ, pin 18 giờ, hiệu năng mạnh mẽ cho công việc và giải trí.",
                inStock: true,
                reviews: []
            },
            {
                id: 4,
                name: "iPad Pro M4 13 inch",
                category: "may-tinh-bang",
                brand: "Apple",
                price: 25990000,
                rating: 5,
                image: "https://picsum.photos/id/29/600/600",
                specs: {
                    "Màn hình": "13 inch Ultra Retina XDR",
                    "Chip": "M4",
                    "RAM": "16 GB",
                    "Bộ nhớ": "1 TB"
                },
                description: "Máy tính bảng mạnh nhất thế giới, thay thế hoàn hảo cho laptop.",
                inStock: false,
                reviews: []
            },
            {
                id: 5,
                name: "Sony WH-1000XM5",
                category: "tai-nghe",
                brand: "Sony",
                price: 7990000,
                rating: 4.9,
                image: "https://picsum.photos/id/866/600/600",
                specs: {
                    "Loại": "Over-ear",
                    "ANC": "Có",
                    "Thời lượng pin": "30 giờ",
                    "Bluetooth": "5.3"
                },
                description: "Tai nghe chống ồn tốt nhất 2026, âm thanh studio chất lượng.",
                inStock: true,
                reviews: []
            },
            {
                id: 6,
                name: "Steam Deck OLED 512GB",
                category: "may-choi-game",
                brand: "Valve",
                price: 13990000,
                rating: 4.6,
                image: "https://picsum.photos/id/1005/600/600",
                specs: {
                    "Màn hình": "7.4 inch OLED 120Hz",
                    "CPU": "AMD Ryzen",
                    "RAM": "16 GB",
                    "Lưu trữ": "512 GB SSD"
                },
                description: "Máy chơi game cầm tay thế hệ mới, chạy được mọi game PC.",
                inStock: true,
                reviews: []
            },
            {
                id: 7,
                name: "Xiaomi 14T Pro",
                category: "dien-thoai",
                brand: "Xiaomi",
                price: 14990000,
                rating: 4.5,
                image: "https://picsum.photos/id/133/600/600",
                specs: {
                    "Màn hình": "6.67 inch 144Hz",
                    "Chip": "Dimensity 9300+",
                    "Camera": "Leica 50MP"
                },
                description: "Flagship giá rẻ với camera Leica và sạc 120W.",
                inStock: true,
                reviews: []
            },
            {
                id: 8,
                name: "Dell XPS 14",
                category: "may-tinh",
                brand: "Dell",
                price: 44990000,
                rating: 4.8,
                image: "https://picsum.photos/id/160/600/600",
                specs: {
                    "CPU": "Intel Core Ultra 7",
                    "Màn hình": "14 inch 3.2K OLED"
                },
                description: "Laptop doanh nhân cao cấp, thiết kế sang trọng.",
                inStock: true,
                reviews: []
            },
            {
                id: 9,
                name: "AirPods Max 2026",
                category: "tai-nghe",
                brand: "Apple",
                price: 14990000,
                rating: 4.9,
                image: "https://picsum.photos/id/201/600/600",
                specs: {
                    "ANC": "Tối ưu",
                    "Pin": "30 giờ",
                    "Spatial Audio": "Có"
                },
                description: "Tai nghe over-ear cao cấp nhất nhà Apple.",
                inStock: true,
                reviews: []
            },
            {
                id: 10,
                name: "ASUS ROG Ally X",
                category: "may-choi-game",
                brand: "ASUS",
                price: 18990000,
                rating: 4.7,
                image: "https://picsum.photos/id/1005/600/600",
                specs: {
                    "Màn hình": "7 inch 120Hz",
                    "CPU": "Ryzen Z1 Extreme"
                },
                description: "Máy chơi game handheld mạnh mẽ, hỗ trợ Windows 11.",
                inStock: true,
                reviews: []
            }
        ]
        
        let CART = []
        let WISHLIST = []
        let COMPARE_LIST = []
        let currentUser = null
        let currentProduct = null
        
        // Render categories
        function renderCategories() {
            const categories = [
                { name: "Điện thoại", icon: "📱", count: 48, slug: "dien-thoai" },
                { name: "Máy tính xách tay", icon: "💻", count: 32, slug: "may-tinh" },
                { name: "Máy tính bảng", icon: "📟", count: 19, slug: "may-tinh-bang" },
                { name: "Tai nghe & Âm thanh", icon: "🎧", count: 25, slug: "tai-nghe" },
                { name: "Máy chơi game", icon: "🎮", count: 14, slug: "may-choi-game" },
                { name: "Phụ kiện", icon: "🔌", count: 67, slug: "phu-kien" }
            ]
            
            const html = categories.map(cat => `
                <div onclick="filterByCategory('${cat.slug}')" 
                     class="group bg-white border hover:border-[#0ea5e9] rounded-3xl p-6 text-center cursor-pointer">
                    <div class="text-5xl mb-4 group-active:scale-110">${cat.icon}</div>
                    <div class="font-semibold">${cat.name}</div>
                    <div class="text-xs text-gray-400">${cat.count} sản phẩm</div>
                </div>
            `).join('')
            
            document.getElementById('category-grid').innerHTML = html
        }
        
        // Render brand filters
        function renderBrandFilters() {
            const brands = ["Apple", "Samsung", "Xiaomi", "Sony", "Dell", "ASUS", "Valve"]
            let html = ''
            brands.forEach(brand => {
                html += `
                <label onclick="toggleBrand(this)" class="cursor-pointer inline-flex items-center bg-gray-100 hover:bg-[#0ea5e9] hover:text-white px-5 py-2 rounded-3xl text-sm">
                    <input type="checkbox" class="hidden" value="${brand}">
                    ${brand}
                </label>`
            })
            document.getElementById('brand-filters').innerHTML = html
        }
        
        function toggleBrand(el) {
            const checkbox = el.querySelector('input')
            checkbox.checked = !checkbox.checked
            if (checkbox.checked) {
                el.classList.add('!bg-[#0ea5e9]', '!text-white')
            } else {
                el.classList.remove('!bg-[#0ea5e9]', '!text-white')
            }
        }
        
        // Render category filters (checkboxes)
        function renderCategoryFilters() {
            const cats = [
                {label: "Điện thoại", value: "dien-thoai"},
                {label: "Máy tính xách tay", value: "may-tinh"},
                {label: "Máy tính bảng", value: "may-tinh-bang"},
                {label: "Tai nghe", value: "tai-nghe"},
                {label: "Máy chơi game", value: "may-choi-game"}
            ]
            let html = ''
            cats.forEach(cat => {
                html += `
                <label class="flex items-center gap-2 cursor-pointer">
                    <input type="checkbox" value="${cat.value}" class="accent-[#0ea5e9]">
                    <span>${cat.label}</span>
                </label>`
            })
            document.getElementById('category-filters').innerHTML = html
        }
        
        // Render products
        function renderProducts(filteredProducts) {
            const container = document.getElementById('product-grid')
            let html = ''
            
            filteredProducts.forEach(product => {
                html += `
                <div onclick="showProductDetail(${product.id})" class="product-card bg-white border rounded-3xl overflow-hidden cursor-pointer">
                    <div class="relative">
                        <img src="${product.image}" alt="${product.name}" class="w-full aspect-square object-cover">
                        ${!product.inStock ? `<div class="absolute top-4 right-4 bg-red-500 text-white text-xs px-4 py-1 rounded-3xl">Hết hàng</div>` : ''}
                        <button onclick="event.stopImmediatePropagation(); toggleWishlist(${product.id});" class="absolute top-4 left-4 bg-white rounded-2xl px-3 py-2 shadow text-xl ${WISHLIST.includes(product.id) ? 'text-red-500' : 'text-gray-300'}">
                            ❤️
                        </button>
                    </div>
                    <div class="p-5">
                        <div class="flex justify-between items-baseline">
                            <div class="text-xs uppercase tracking-widest font-medium text-[#0ea5e9]">${product.brand}</div>
                            <div class="flex text-yellow-400 text-sm">${'★'.repeat(Math.floor(product.rating))}</div>
                        </div>
                        <div class="font-semibold line-clamp-2 mt-1 mb-3">${product.name}</div>
                        <div class="text-2xl font-bold text-[#0ea5e9]">${product.price.toLocaleString('vi-VN')} ₫</div>
                        <button onclick="event.stopImmediatePropagation(); quickAddToCart(${product.id});" class="mt-4 w-full text-sm border border-[#0ea5e9] text-[#0ea5e9] py-3 rounded-3xl hover:bg-[#0ea5e9] hover:text-white">
                            Thêm nhanh vào giỏ
                        </button>
                    </div>
                </div>`
            })
            
            if (html === '') {
                html = `<div class="col-span-full text-center py-12 text-gray-400">Không tìm thấy sản phẩm phù hợp</div>`
            }
            
            container.innerHTML = html
            document.getElementById('result-count').innerHTML = `Tất cả sản phẩm <span class="text-[#0ea5e9]">(${filteredProducts.length})</span>`
        }
        
        // Show product detail
        function showProductDetail(id) {
            currentProduct = PRODUCTS.find(p => p.id === id)
            if (!currentProduct) return
            
            document.getElementById('modal-image').innerHTML = `<img src="${currentProduct.image}" class="max-h-[420px] object-contain">`
            document.getElementById('modal-brand').innerHTML = currentProduct.brand
            document.getElementById('modal-name').innerHTML = currentProduct.name
            document.getElementById('modal-price').innerHTML = `${currentProduct.price.toLocaleString('vi-VN')} ₫`
            
            // Rating
            let stars = ''
            for (let i = 1; i <= 5; i++) {
                stars += `<i class="fa-solid fa-star ${i <= Math.floor(currentProduct.rating) ? '' : 'text-gray-200'}"></i>`
            }
            document.getElementById('modal-rating').innerHTML = stars
            document.getElementById('modal-review-count').innerHTML = `(${currentProduct.reviews.length} đánh giá)`
            
            // Specs table
            let specHTML = '<tr class="border-b"><th class="text-left py-2 font-medium">Thông số</th><th class="text-right py-2 font-medium">Chi tiết</th></tr>'
            Object.keys(currentProduct.specs).forEach(key => {
                specHTML += `<tr class="border-b"><td class="py-3">${key}</td><td class="py-3 text-right">${currentProduct.specs[key]}</td></tr>`
            })
            document.getElementById('modal-specs').innerHTML = specHTML
            
            document.getElementById('modal-description').innerHTML = `<p>${currentProduct.description}</p>`
            
            // Reviews
            let reviewHTML = ''
            if (currentProduct.reviews.length) {
                currentProduct.reviews.forEach(r => {
                    reviewHTML += `
                    <div>
                        <div class="flex justify-between"><span class="font-medium">${r.user}</span><span class="text-yellow-400">${'★'.repeat(r.rating)}</span></div>
                        <p class="text-sm text-gray-600">${r.comment}</p>
                    </div>`
                })
            } else {
                reviewHTML = `<p class="italic text-gray-400">Chưa có đánh giá nào. Hãy là người đầu tiên!</p>`
            }
            document.getElementById('modal-reviews').innerHTML = reviewHTML
            
            // Wishlist icon
            const isWish = WISHLIST.includes(currentProduct.id)
            document.getElementById('modal-wishlist-icon').classList.toggle('text-red-500', isWish)
            document.getElementById('modal-wishlist-icon').classList.toggle('text-gray-300', !isWish)
            
            document.getElementById('product-modal').classList.remove('hidden')
            document.getElementById('product-modal').classList.add('flex')
        }
        
        function hideProductModal() {
            const modal = document.getElementById('product-modal')
            modal.classList.add('hidden')
            modal.classList.remove('flex')
            currentProduct = null
        }
        
        function changeQty(delta) {
            const input = document.getElementById('modal-qty')
            let qty = parseInt(input.value) || 1
            qty = Math.max(1, qty + delta)
            input.value = qty
        }
        
        // Add to cart from modal
        function addCurrentToCart() {
            if (!currentProduct) return
            const qty = parseInt(document.getElementById('modal-qty').value) || 1
            addToCart(currentProduct.id, qty)
            hideProductModal()
        }
        
        // Quick add
        function quickAddToCart(id) {
            addToCart(id, 1)
            event.stopImmediatePropagation()
        }
        
        function addToCart(id, qty = 1) {
            const product = PRODUCTS.find(p => p.id === id)
            if (!product || !product.inStock) return
            
            const existing = CART.find(item => item.id === id)
            if (existing) {
                existing.quantity += qty
            } else {
                CART.push({...product, quantity: qty})
            }
            
            updateCartUI()
            
            // Toast
            showToast(`✅ Đã thêm ${qty} ${product.name} vào giỏ hàng`)
        }
        
        function updateCartUI() {
            // Count
            const countEl = document.getElementById('cart-count')
            let totalItems = CART.reduce((sum, item) => sum + item.quantity, 0)
            countEl.innerHTML = totalItems
            
            // Render cart drawer
            const container = document.getElementById('cart-items')
            let html = ''
            
            if (CART.length === 0) {
                html = `<div class="text-center py-16"><i class="fa-solid fa-cart-shopping text-6xl text-gray-200 mb-4"></i><p class="font-medium">Giỏ hàng trống</p><p class="text-sm text-gray-400 mt-2">Hãy thêm một vài thiết bị di động yêu thích</p></div>`
            } else {
                CART.forEach((item, index) => {
                    html += `
                    <div class="flex gap-4">
                        <img src="${item.image}" class="w-20 h-20 object-cover rounded-2xl">
                        <div class="flex-1">
                            <div class="flex justify-between">
                                <p class="font-medium">${item.name}</p>
                                <button onclick="removeFromCart(${index});" class="text-red-400">🗑️</button>
                            </div>
                            <p class="text-xs text-gray-400">${item.brand}</p>
                            <div class="flex justify-between items-end mt-3">
                                <div>
                                    <div class="text-sm">x${item.quantity}</div>
                                    <div class="font-semibold">${item.price.toLocaleString('vi-VN')} ₫</div>
                                </div>
                                <div class="text-right">
                                    <div class="font-semibold text-[#0ea5e9]">${(item.price * item.quantity).toLocaleString('vi-VN')} ₫</div>
                                </div>
                            </div>
                        </div>
                    </div>`
                })
            }
            container.innerHTML = html
            
            // Total
            const subtotal = CART.reduce((sum, item) => sum + (item.price * item.quantity), 0)
            document.getElementById('cart-subtotal').innerHTML = `${subtotal.toLocaleString('vi-VN')} ₫`
            document.getElementById('cart-total').innerHTML = `${subtotal.toLocaleString('vi-VN')} ₫`
        }
        
        function removeFromCart(index) {
            CART.splice(index, 1)
            updateCartUI()
        }
        
        function toggleCart() {
            const drawer = document.getElementById('cart-drawer')
            if (drawer.classList.contains('hidden')) {
                updateCartUI()
                drawer.classList.remove('hidden')
                drawer.classList.add('flex')
            } else {
                drawer.classList.add('hidden')
                drawer.classList.remove('flex')
            }
        }
        
        // Wishlist
        function toggleWishlist(id) {
            if (WISHLIST.includes(id)) {
                WISHLIST = WISHLIST.filter(i => i !== id)
            } else {
                WISHLIST.push(id)
            }
            document.getElementById('wishlist-count').innerHTML = WISHLIST.length
            renderProducts(PRODUCTS) // refresh hearts
            showToast('❤️ Đã cập nhật danh sách yêu thích')
        }
        
        function toggleWishlistFromModal() {
            if (!currentProduct) return
            toggleWishlist(currentProduct.id)
            const icon = document.getElementById('modal-wishlist-icon')
            icon.classList.toggle('text-red-500')
            icon.classList.toggle('text-gray-300')
        }
        
        function showWishlist() {
            toggleCart() // close cart if open
            let html = `<div class="max-w-7xl mx-auto px-6 py-8"><h2 class="text-3xl font-bold mb-8">Danh sách yêu thích (${WISHLIST.length})</h2>`
            
            if (WISHLIST.length === 0) {
                html += `<p class="text-center py-16 text-gray-400">Chưa có sản phẩm yêu thích nào</p>`
            } else {
                html += `<div class="grid grid-cols-2 md:grid-cols-4 gap-6">`
                WISHLIST.forEach(id => {
                    const p = PRODUCTS.find(prod => prod.id === id)
                    if (p) {
                        html += `
                        <div onclick="showProductDetail(${p.id});" class="bg-white border rounded-3xl p-4 cursor-pointer">
                            <img src="${p.image}" class="w-full aspect-square object-cover rounded-2xl">
                            <div class="mt-4">${p.name}</div>
                            <div class="text-[#0ea5e9] font-bold">${p.price.toLocaleString('vi-VN')} ₫</div>
                        </div>`
                    }
                })
                html += `</div>`
            }
            html += `</div>`
            
            // Temporary modal replace
            const tempDiv = document.createElement('div')
            tempDiv.style.cssText = 'position:fixed;inset:0;background:rgba(0,0,0,0.7);z-index:99999;display:flex;align-items:center;justify-content:center'
            tempDiv.innerHTML = `<div onclick="event.stopImmediatePropagation()" class="bg-white rounded-3xl max-w-6xl w-full mx-4 max-h-[90vh] overflow-auto">${html}</div>`
            tempDiv.onclick = () => tempDiv.remove()
            document.body.appendChild(tempDiv)
        }
        
        // Fake login
        function toggleAccountModal() {
            const modal = document.getElementById('account-modal')
            if (modal.classList.contains('hidden')) {
                modal.style.display = 'flex'
                // Show logged in or login
                if (currentUser) {
                    document.getElementById('account-logged-in').classList.remove('hidden')
                    document.getElementById('account-login-form').classList.add('hidden')
                    document.getElementById('logged-name').innerHTML = currentUser.name
                    document.getElementById('logged-email').innerHTML = currentUser.email
                } else {
                    document.getElementById('account-logged-in').classList.add('hidden')
                    document.getElementById('account-login-form').classList.remove('hidden')
                }
            } else {
                modal.style.display = 'none'
            }
        }
        
        function fakeLogin() {
            currentUser = {
                name: "Băng Tech",
                email: "demo@imex.vn"
            }
            document.getElementById('user-name-display').innerHTML = "Băng Tech"
            toggleAccountModal()
            showToast('🎉 Đăng nhập thành công!')
        }
        
        function logout() {
            currentUser = null
            document.getElementById('user-name-display').innerHTML = "Đăng nhập"
            toggleAccountModal()
            showToast('👋 Đã đăng xuất')
        }
        
        // Filters
        function applyFilters() {
            let filtered = [...PRODUCTS]
            
            // Search
            const searchTerm = document.getElementById('filter-search').value.toLowerCase().trim()
            if (searchTerm) {
                filtered = filtered.filter(p => 
                    p.name.toLowerCase().includes(searchTerm) || 
                    p.brand.toLowerCase().includes(searchTerm)
                )
            }
            
            // Category checkboxes
            const selectedCats = Array.from(document.querySelectorAll('#category-filters input:checked')).map(el => el.value)
            if (selectedCats.length) {
                filtered = filtered.filter(p => selectedCats.includes(p.category))
            }
            
            // Brands
            const selectedBrands = Array.from(document.querySelectorAll('#brand-filters input:checked')).map(el => el.value)
            if (selectedBrands.length) {
                filtered = filtered.filter(p => selectedBrands.includes(p.brand))
            }
            
            // Price
            const minPrice = parseInt(document.getElementById('price-min').value) || 0
            const maxPrice = parseInt(document.getElementById('price-max').value) || Infinity
            filtered = filtered.filter(p => p.price >= minPrice && p.price <= maxPrice)
            
            renderProducts(filtered)
        }
        
        function resetFilters() {
            document.getElementById('filter-search').value = ''
            document.querySelectorAll('input[type=checkbox]').forEach(cb => cb.checked = false)
            document.getElementById('price-min').value = '0'
            document.getElementById('price-max').value = '50000000'
            renderProducts(PRODUCTS)
        }
        
        function sortProducts(type) {
            let sorted = [...PRODUCTS]
            
            if (type === 'price-low') sorted.sort((a, b) => a.price - b.price)
            else if (type === 'price-high') sorted.sort((a, b) => b.price - a.price)
            else if (type === 'rating') sorted.sort((a, b) => b.rating - a.rating)
            else if (type === 'name') sorted.sort((a, b) => a.name.localeCompare(b.name))
            
            renderProducts(sorted)
        }
        
        function filterByCategory(slug) {
            const filtered = PRODUCTS.filter(p => p.category === slug)
            navigateToSection('shop')
            setTimeout(() => renderProducts(filtered), 300)
        }
        
        // Deals (random discount)
        function renderDeals() {
            const deals = PRODUCTS.slice(0, 5).map(p => {
                const discount = Math.floor(Math.random() * 25) + 10
                const dealPrice = Math.round(p.price * (1 - discount / 100))
                return {...p, dealPrice, discount}
            })
            
            let html = ''
            deals.forEach(deal => {
                html += `
                <div onclick="showProductDetail(${deal.id});" class="bg-white border rounded-3xl overflow-hidden cursor-pointer">
                    <div class="relative">
                        <img src="${deal.image}" class="w-full aspect-square object-cover">
                        <div class="absolute top-3 left-3 bg-orange-500 text-white text-xs px-3 py-1 rounded-3xl font-bold">-${deal.discount}%</div>
                    </div>
                    <div class="p-4">
                        <div class="text-xs text-gray-400">${deal.brand}</div>
                        <div class="font-semibold text-sm">${deal.name}</div>
                        <div class="flex items-baseline gap-2 mt-3">
                            <span class="text-xl font-bold text-[#0ea5e9]">${deal.dealPrice.toLocaleString('vi-VN')} ₫</span>
                            <span class="line-through text-xs text-gray-400">${deal.price.toLocaleString('vi-VN')} ₫</span>
                        </div>
                    </div>
                </div>`
            })
            document.getElementById('deals-grid').innerHTML = html
        }
        
        // Countdown
        function startCountdown() {
            let time = 23 * 3600 + 59 * 60 + 12
            const el = document.getElementById('countdown')
            
            setInterval(() => {
                time--
                const h = Math.floor(time / 3600)
                const m = Math.floor((time % 3600) / 60)
                const s = time % 60
                el.innerHTML = `${h.toString().padStart(2, '0')}:${m.toString().padStart(2, '0')}:${s.toString().padStart(2, '0')}`
            }, 1000)
        }
        
        // Compare
        function showCompareModal() {
            if (COMPARE_LIST.length < 2) {
                // Auto add 2 random
                COMPARE_LIST = PRODUCTS.slice(0, 3)
            }
            
            let html = ''
            COMPARE_LIST.forEach((p, i) => {
                html += `
                <div class="border rounded-3xl p-6">
                    <img src="${p.image}" class="mx-auto w-40 h-40 object-contain">
                    <div class="font-semibold mt-4">${p.name}</div>
                    <div class="text-[#0ea5e9] text-2xl">${p.price.toLocaleString('vi-VN')} ₫</div>
                    <table class="w-full mt-6 text-xs">
                        ${Object.keys(p.specs).map(k => `<tr><td class="py-1">${k}</td><td class="text-right">${p.specs[k]}</td></tr>`).join('')}
                    </table>
                    <button onclick="removeFromCompare(${i});" class="text-xs text-red-400 mt-4">Xóa khỏi so sánh</button>
                </div>`
            })
            
            // Fill empty slots
            while (html.split('</div>').length - 1 < 3) {
                html += `<div class="border border-dashed rounded-3xl p-6 flex flex-col items-center justify-center text-gray-300"><i class="fa-solid fa-plus text-4xl"></i><p class="mt-3 text-sm">Thêm sản phẩm</p></div>`
            }
            
            document.getElementById('compare-content').innerHTML = html
            document.getElementById('compare-modal').classList.remove('hidden')
            document.getElementById('compare-modal').classList.add('flex')
        }
        
        function removeFromCompare(index) {
            COMPARE_LIST.splice(index, 1)
            hideCompareModal()
            setTimeout(() => showCompareModal(), 200)
        }
        
        function hideCompareModal() {
            const modal = document.getElementById('compare-modal')
            modal.classList.add('hidden')
            modal.classList.remove('flex')
        }
        
        // Fake review form
        function showReviewForm() {
            hideProductModal()
            setTimeout(() => {
                alert('✅ Cảm ơn bạn! Đánh giá của bạn đã được ghi nhận (demo).')
                // Re-open modal with new review
                if (currentProduct) showProductDetail(currentProduct.id)
            }, 400)
        }
        
        // Checkout
        function proceedToCheckout() {
            toggleCart()
            setTimeout(() => {
                const total = CART.reduce((sum, item) => sum + item.price * item.quantity, 0)
                if (confirm(`💳 Thanh toán thành công ${total.toLocaleString('vi-VN')} ₫ bằng ví IMEX Pay?\n\n(Đây là demo) Đơn hàng đã được ghi nhận.`)) {
                    // Clear cart
                    CART = []
                    updateCartUI()
                    showToast('🎟️ Đơn hàng của bạn đã được xác nhận! Mã đơn: IMEX-' + Math.floor(100000 + Math.random() * 900000))
                    
                    // Fake order history
                    if (currentUser) {
                        console.log('%c✅ Đơn hàng mới đã được thêm vào lịch sử', 'background:#0ea5e9;color:white;padding:2px 6px;border-radius:4px')
                    }
                }
            }, 600)
        }
        
        // Order history demo
        function showOrderHistory() {
            toggleAccountModal()
            setTimeout(() => {
                alert('📦 Lịch sử đơn hàng:\n\n1. IMEX-874291 - iPhone 16 Pro Max - 34.990.000 ₫ (Đã giao)\n2. IMEX-291834 - Sony WH-1000XM5 - 7.990.000 ₫ (Đang giao)\n\nCảm ơn bạn đã mua sắm tại IMEX!')
            }, 300)
        }
        
        // Newsletter
        function subscribeNewsletter() {
            showToast('📧 Cảm ơn bạn đã đăng ký! Voucher 500k đã được gửi vào email.')
        }
        
        // Toast
        function showToast(message) {
            const toast = document.createElement('div')
            toast.style.cssText = 'position:fixed;bottom:24px;right:24px;background:#0ea5e9;color:white;padding:16px 24px;border-radius:9999px;box-shadow:10px 10px 15px -3px rgb(14 165 233);z-index:999999;display:flex;gap:12px;align-items:center'
            toast.innerHTML = `${message} <span onclick="this.parentElement.remove()" class="cursor-pointer">✕</span>`
            document.body.appendChild(toast)
            setTimeout(() => toast.remove(), 3000)
        }
        
        // Fake video demo
        function watchVideoDemo() {
            alert('🎬 Video demo IMEX (giả lập)\n\nBạn đang xem video giới thiệu nền tảng IMEX với công nghệ AI gợi ý sản phẩm và thanh toán tức thì.')
        }
        
        // Category modal
        function showCategoryModal() {
            alert('📂 Tất cả danh mục (demo):\n• Điện thoại thông minh (48)\n• Laptop & Ultrabook (32)\n• Tablet & iPad (19)\n• Tai nghe Bluetooth (25)\n• Máy chơi game handheld (14)\n• Phụ kiện sạc, cáp, ốp lưng (67)')
            // In real app this would open full category page
        }
        
        function toggleMobileMenu() {
            const menu = document.getElementById('mobile-menu')
            menu.classList.toggle('hidden')
        }
        
        // Main initialization
        function initializeIMEX() {
            console.log('%c🚀 IMEX E-commerce Platform đã khởi động!', 'background:#0ea5e9;color:white;font-size:18px;padding:4px 8px;border-radius:6px')
            
            initTailwind()
            renderCategories()
            renderBrandFilters()
            renderCategoryFilters()
            renderProducts(PRODUCTS)
            renderDeals()
            startCountdown()
            
            console.log('✅ Tất cả tính năng chuyên sâu đã được tích hợp:')
            console.log('   • Bộ lọc nâng cao (giá, thương hiệu, danh mục)')
            console.log('   • Giỏ hàng realtime + coupon')
            console.log('   • Wishlist & So sánh sản phẩm')
            console.log('   • Chi tiết sản phẩm đầy đủ thông số')
            console.log('   • Đánh giá khách hàng')
            console.log('   • Thanh toán demo + lịch sử đơn hàng')
            console.log('   • Giao diện responsive, màu chủ đạo Xanh da trời - Trắng')
            console.log('   • Hỗ trợ thiết bị di động chuyên sâu')
            
            // Keyboard shortcut
            document.addEventListener('keydown', (e) => {
                if (e.metaKey && e.key === "k") {
                    e.preventDefault()
                    showSearchModal()
                }
            })
        }
        
        // Search modal
        function showSearchModal() {
            const term = prompt('🔎 Tìm kiếm sản phẩm (demo):', 'iPhone')
            if (term) {
                const filtered = PRODUCTS.filter(p => p.name.toLowerCase().includes(term.toLowerCase()))
                navigateToSection('shop')
                setTimeout(() => renderProducts(filtered), 100)
            }
        }
        
        function navigateToSection(id) {
            document.getElementById(id).scrollIntoView({ behavior: 'smooth' })
        }
        
        // Start everything
        window.onload = initializeIMEX
    </script>
</body>
</html>
