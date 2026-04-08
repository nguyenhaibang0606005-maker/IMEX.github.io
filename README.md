# IMEX.github.io
Nền tảng thương mại điện tử chuyên biệt thiết bị di động 
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>IMEX - Thương mại điện tử thiết bị di động B2B & B2C</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&amp;family=Space+Grotesk:wght@500;600&display=swap');
        
        :root {
            --primary: #00d4ff;
        }
        
        * {
            transition-property: color, background-color, border-color, text-decoration-color, fill, stroke;
            transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1);
            transition-duration: 150ms;
        }
        
        .product-card {
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        }
        
        .product-card:hover {
            transform: translateY(-4px);
            box-shadow: 0 20px 25px -5px rgb(0 212 255 / 0.1), 0 8px 10px -6px rgb(0 212 255 / 0.1);
        }
        
        .modal {
            animation: modalPop 0.3s ease-out;
        }
        
        @keyframes modalPop {
            0% { transform: scale(0.95); opacity: 0; }
            100% { transform: scale(1); opacity: 1; }
        }
        
        .cart-item {
            animation: slideIn 0.3s ease-out forwards;
        }
    </style>
</head>
<body class="bg-gray-950 text-white font-sans">
    <!-- NAVBAR -->
    <nav class="bg-black border-b border-white/10 sticky top-0 z-50">
        <div class="max-w-7xl mx-auto px-6">
            <div class="flex items-center justify-between h-16">
                <!-- Logo -->
                <div class="flex items-center gap-3">
                    <div class="w-9 h-9 bg-cyan-400 rounded-2xl flex items-center justify-center text-black font-bold text-2xl">📱</div>
                    <div>
                        <span class="text-2xl font-semibold tracking-tighter">IMEX</span>
                        <span class="text-xs text-cyan-400 font-medium block -mt-1">IMPORT • EXPORT</span>
                    </div>
                </div>

                <!-- Menu -->
                <div class="hidden md:flex items-center gap-8 text-sm font-medium">
                    <a onclick="navigateTo('home')" class="hover:text-cyan-400 cursor-pointer flex items-center gap-1">
                        <i class="fas fa-home"></i>
                        <span>Trang chủ</span>
                    </a>
                    <a onclick="navigateTo('products')" class="hover:text-cyan-400 cursor-pointer flex items-center gap-1">
                        <i class="fas fa-mobile-alt"></i>
                        <span>Sản phẩm</span>
                    </a>
                    <a onclick="navigateTo('categories')" class="hover:text-cyan-400 cursor-pointer flex items-center gap-1">
                        <i class="fas fa-th-large"></i>
                        <span>Danh mục</span>
                    </a>
                    <a onclick="navigateTo('orders')" class="hover:text-cyan-400 cursor-pointer flex items-center gap-1">
                        <i class="fas fa-truck"></i>
                        <span>Đơn hàng</span>
                    </a>
                </div>

                <!-- Right side -->
                <div class="flex items-center gap-4">
                    <!-- Search -->
                    <div onclick="navigateTo('products')" class="hidden sm:flex items-center bg-white/10 hover:bg-white/20 text-white px-4 h-10 rounded-3xl text-sm cursor-pointer border border-white/10">
                        <i class="fas fa-search mr-2"></i>
                        Tìm iPhone, MacBook, AirPods...
                    </div>

                    <!-- Cart -->
                    <div onclick="showCart()" class="relative cursor-pointer flex items-center gap-2 hover:text-cyan-400">
                        <i class="fas fa-shopping-cart text-2xl"></i>
                        <span id="cart-count" class="absolute -top-1 -right-1 bg-cyan-400 text-black text-[10px] font-bold w-5 h-5 rounded-full flex items-center justify-center">0</span>
                        <span class="hidden md:block text-sm font-medium">Giỏ hàng</span>
                    </div>

                    <!-- User -->
                    <div onclick="showUserModal()" class="flex items-center gap-2 cursor-pointer">
                        <div id="user-avatar" class="w-8 h-8 bg-gradient-to-br from-cyan-400 to-blue-600 rounded-2xl flex items-center justify-center text-sm font-bold">
                            👤
                        </div>
                        <div>
                            <div id="user-name" class="text-sm font-semibold">Khách B2C</div>
                            <div id="user-type-badge" class="text-[10px] px-2 py-px bg-cyan-400 text-black rounded-full font-medium inline-block">B2C</div>
                        </div>
                    </div>

                    <!-- Mobile menu -->
                    <button onclick="toggleMobileMenu()" class="md:hidden text-2xl">
                        <i class="fas fa-bars"></i>
                    </button>
                </div>
            </div>
        </div>

        <!-- Mobile menu -->
        <div id="mobile-menu" class="hidden md:hidden bg-black border-t border-white/10 px-6 py-4">
            <div class="flex flex-col gap-4 text-sm">
                <a onclick="navigateTo('home');toggleMobileMenu()" class="flex items-center gap-3 py-2"><i class="fas fa-home w-5"></i> Trang chủ</a>
                <a onclick="navigateTo('products');toggleMobileMenu()" class="flex items-center gap-3 py-2"><i class="fas fa-mobile-alt w-5"></i> Sản phẩm</a>
                <a onclick="navigateTo('categories');toggleMobileMenu()" class="flex items-center gap-3 py-2"><i class="fas fa-th-large w-5"></i> Danh mục</a>
                <a onclick="navigateTo('orders');toggleMobileMenu()" class="flex items-center gap-3 py-2"><i class="fas fa-truck w-5"></i> Đơn hàng</a>
                <div class="pt-4 border-t border-white/10">
                    <button onclick="switchRole();toggleMobileMenu()" 
                            class="w-full bg-white/10 hover:bg-white/20 text-white py-3 rounded-3xl text-sm font-medium flex items-center justify-center gap-2">
                        <i class="fas fa-exchange-alt"></i>
                        Chuyển B2B ↔ B2C
                    </button>
                </div>
            </div>
        </div>
    </nav>

    <!-- HOME SECTION -->
    <div id="home-section" class="section">
        <div class="max-w-7xl mx-auto px-6 py-12">
            <!-- Hero -->
            <div class="bg-gradient-to-r from-cyan-400/10 to-blue-600/10 rounded-3xl p-10 md:p-16 flex flex-col md:flex-row items-center gap-10">
                <div class="md:w-1/2">
                    <div class="inline-flex items-center gap-2 bg-white/10 text-white text-sm font-medium px-4 h-8 rounded-3xl mb-6">
                        🌍 IMEX • Nhập khẩu - Xuất khẩu
                    </div>
                    <h1 class="text-5xl md:text-6xl font-bold tracking-tighter leading-none mb-4">
                        Thiết bị di động<br>chất lượng cao<br>cho B2B &amp; B2C
                    </h1>
                    <p class="text-xl text-gray-400 mb-8 max-w-md">
                        Điện thoại, máy tính, tai nghe, máy chơi game... 
                        Nhập khẩu trực tiếp từ Mỹ, Hàn, Nhật • Giao hàng toàn quốc
                    </p>
                    <div class="flex gap-4">
                        <button onclick="navigateTo('products')" 
                                class="bg-white text-black px-8 h-14 rounded-3xl font-semibold text-lg flex items-center gap-3 hover:scale-105">
                            <i class="fas fa-mobile-alt"></i>
                            Khám phá sản phẩm
                        </button>
                        <button onclick="showQuoteModal()" 
                                class="border border-white/30 hover:border-cyan-400 px-8 h-14 rounded-3xl font-semibold text-lg flex items-center gap-3">
                            <i class="fas fa-handshake"></i>
                            Yêu cầu báo giá B2B
                        </button>
                    </div>
                    <div class="flex items-center gap-8 mt-12 text-sm">
                        <div class="flex items-center gap-2">
                            <i class="fas fa-shipping-fast text-cyan-400"></i>
                            <div>
                                <div class="font-semibold">Giao hàng nhanh</div>
                                <div class="text-gray-400">2-5 ngày toàn quốc</div>
                            </div>
                        </div>
                        <div class="flex items-center gap-2">
                            <i class="fas fa-globe text-cyan-400"></i>
                            <div>
                                <div class="font-semibold">Xuất khẩu 15 quốc gia</div>
                                <div class="text-gray-400">Hỗ trợ B2B quốc tế</div>
                            </div>
                        </div>
                        <div class="flex items-center gap-2">
                            <i class="fas fa-lock text-cyan-400"></i>
                            <div>
                                <div class="font-semibold">Bảo hành chính hãng</div>
                                <div class="text-gray-400">12-24 tháng</div>
                            </div>
                        </div>
                    </div>
                </div>
                
                <div class="md:w-1/2 flex justify-center">
                    <div class="relative">
                        <img src="https://picsum.photos/id/1015/600/520" alt="iPhone 16 Pro" 
                             class="rounded-3xl shadow-2xl shadow-cyan-400/30 max-w-[420px] rotate-[-8deg]">
                        <div class="absolute -top-6 -right-6 bg-white text-black text-sm font-bold px-5 py-2 rounded-3xl shadow-xl flex items-center gap-2">
                            <span class="text-cyan-400">🔥</span>
                            BÁN CHẠY NHẤT
                        </div>
                    </div>
                </div>
            </div>

            <!-- Featured products -->
            <div class="mt-16">
                <div class="flex justify-between items-end mb-8">
                    <h2 class="text-3xl font-semibold">Sản phẩm nổi bật</h2>
                    <a onclick="navigateTo('products')" class="text-cyan-400 flex items-center gap-2 text-sm font-medium">
                        Xem tất cả <i class="fas fa-arrow-right"></i>
                    </a>
                </div>
                <div id="featured-products" class="grid grid-cols-2 md:grid-cols-4 lg:grid-cols-6 gap-6">
                    <!-- JS will render here -->
                </div>
            </div>
        </div>
    </div>

    <!-- PRODUCTS SECTION -->
    <div id="products-section" class="section hidden">
        <div class="max-w-7xl mx-auto px-6 py-10">
            <h1 class="text-4xl font-semibold mb-8">Tất cả sản phẩm thiết bị di động</h1>
            
            <!-- Filters -->
            <div class="flex flex-wrap gap-4 mb-8">
                <div class="flex-1 min-w-[280px]">
                    <div class="relative">
                        <input id="search-input" 
                               onkeyup="if(event.key==='Enter') filterProducts()"
                               type="text" 
                               placeholder="Tìm kiếm điện thoại, laptop, tai nghe..." 
                               class="w-full bg-white/10 border border-white/10 rounded-3xl px-6 h-12 text-white placeholder:text-gray-400 focus:outline-none focus:border-cyan-400">
                        <i onclick="filterProducts()" class="fas fa-search absolute right-6 top-1/2 -translate-y-1/2 text-cyan-400"></i>
                    </div>
                </div>
                
                <select id="category-filter" onchange="filterProducts()" 
                        class="bg-white/10 border border-white/10 rounded-3xl px-6 h-12 text-white">
                    <option value="">Tất cả danh mục</option>
                    <option value="dien-thoai">Điện thoại</option>
                    <option value="may-tinh">Máy tính xách tay</option>
                    <option value="may-tinh-bang">Máy tính bảng</option>
                    <option value="tai-nghe">Tai nghe</option>
                    <option value="may-choi-game">Máy chơi game</option>
                </select>
                
                <div class="flex items-center gap-2 bg-white/10 border border-white/10 rounded-3xl px-6 h-12">
                    <span class="text-sm text-gray-400">Giá từ</span>
                    <input id="price-min" type="number" placeholder="5tr" class="bg-transparent w-20 focus:outline-none text-right">
                    <span class="text-sm text-gray-400">đến</span>
                    <input id="price-max" type="number" placeholder="50tr" class="bg-transparent w-20 focus:outline-none text-right">
                    <button onclick="filterProducts()" class="ml-2 text-cyan-400"><i class="fas fa-filter"></i></button>
                </div>

                <button onclick="resetFilters()" 
                        class="text-sm px-6 border border-white/30 hover:border-white/60 rounded-3xl flex items-center gap-2">
                    <i class="fas fa-redo"></i> Reset
                </button>

                <div class="ml-auto flex items-center text-sm font-medium">
                    <span id="result-count" class="text-gray-400 mr-3">12 sản phẩm</span>
                    <span onclick="switchRole()" class="cursor-pointer flex items-center gap-2 bg-cyan-400/10 text-cyan-400 px-5 h-10 rounded-3xl">
                        <i class="fas fa-exchange-alt"></i>
                        <span id="current-role-filter">Chế độ: B2C</span>
                    </span>
                </div>
            </div>

            <!-- Product grid -->
            <div id="product-grid" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-5 gap-6">
                <!-- JS renders cards here -->
            </div>
        </div>
    </div>

    <!-- CATEGORIES SECTION -->
    <div id="categories-section" class="section hidden max-w-7xl mx-auto px-6 py-10">
        <h1 class="text-4xl font-semibold mb-8">Danh mục sản phẩm</h1>
        <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-5 gap-6">
            <div onclick="selectCategory('dien-thoai')" class="bg-white/5 hover:bg-white/10 rounded-3xl p-8 flex flex-col items-center text-center cursor-pointer">
                <div class="text-6xl mb-6">📱</div>
                <h3 class="text-2xl font-semibold">Điện thoại</h3>
                <p class="text-cyan-400 text-sm mt-2">iPhone, Samsung, Xiaomi...</p>
            </div>
            <div onclick="selectCategory('may-tinh')" class="bg-white/5 hover:bg-white/10 rounded-3xl p-8 flex flex-col items-center text-center cursor-pointer">
                <div class="text-6xl mb-6">💻</div>
                <h3 class="text-2xl font-semibold">Máy tính xách tay</h3>
                <p class="text-cyan-400 text-sm mt-2">MacBook, Dell, HP, ASUS...</p>
            </div>
            <div onclick="selectCategory('may-tinh-bang')" class="bg-white/5 hover:bg-white/10 rounded-3xl p-8 flex flex-col items-center text-center cursor-pointer">
                <div class="text-6xl mb-6">📟</div>
                <h3 class="text-2xl font-semibold">Máy tính bảng</h3>
                <p class="text-cyan-400 text-sm mt-2">iPad, Galaxy Tab, Lenovo...</p>
            </div>
            <div onclick="selectCategory('tai-nghe')" class="bg-white/5 hover:bg-white/10 rounded-3xl p-8 flex flex-col items-center text-center cursor-pointer">
                <div class="text-6xl mb-6">🎧</div>
                <h3 class="text-2xl font-semibold">Tai nghe</h3>
                <p class="text-cyan-400 text-sm mt-2">AirPods, Sony, Bose...</p>
            </div>
            <div onclick="selectCategory('may-choi-game')" class="bg-white/5 hover:bg-white/10 rounded-3xl p-8 flex flex-col items-center text-center cursor-pointer">
                <div class="text-6xl mb-6">🎮</div>
                <h3 class="text-2xl font-semibold">Máy chơi game</h3>
                <p class="text-cyan-400 text-sm mt-2">Nintendo Switch, Steam Deck...</p>
            </div>
        </div>
    </div>

    <!-- ORDERS SECTION -->
    <div id="orders-section" class="section hidden max-w-7xl mx-auto px-6 py-10">
        <h1 class="text-4xl font-semibold mb-6">Đơn hàng của bạn</h1>
        <div id="order-list" class="space-y-6">
            <!-- JS renders orders -->
        </div>
    </div>

    <!-- PRODUCT DETAIL MODAL -->
    <div id="product-modal" onclick="if(event.target.id==='product-modal')hideModal()" 
         class="hidden fixed inset-0 bg-black/70 z-[9999] flex items-center justify-center p-6">
        <div onclick="event.stopImmediatePropagation()" 
             class="modal bg-gray-900 max-w-2xl w-full rounded-3xl overflow-hidden">
            <div class="flex flex-col md:flex-row">
                <div id="modal-image" class="md:w-2/5 bg-gradient-to-br from-gray-800 to-black p-8 flex items-center justify-center text-8xl">
                </div>
                <div class="md:w-3/5 p-8">
                    <div id="modal-category-badge" class="inline-block text-xs px-4 py-1 bg-cyan-400 text-black rounded-3xl font-medium mb-2"></div>
                    <h2 id="modal-name" class="text-3xl font-semibold mb-2"></h2>
                    <div class="flex items-baseline gap-3 mb-6">
                        <span id="modal-price" class="text-4xl font-bold text-cyan-400"></span>
                        <span id="modal-original-price" class="line-through text-gray-400 text-xl"></span>
                        <span id="modal-role-label" class="text-xs bg-amber-400 text-black px-3 py-px rounded-full"></span>
                    </div>
                    <p id="modal-description" class="text-gray-300 mb-8"></p>
                    
                    <!-- B2B special -->
                    <div id="b2b-options" class="hidden bg-amber-400/10 border border-amber-400/30 rounded-3xl p-5 mb-8">
                        <div class="flex items-center justify-between text-amber-400 mb-4 text-sm">
                            <span class="font-medium">Chế độ B2B - Giá sỉ</span>
                            <span id="b2b-quantity-label"></span>
                        </div>
                        <input id="bulk-quantity" type="number" value="10" min="5" 
                               class="w-full h-12 bg-transparent border border-amber-400/30 rounded-3xl px-6 text-center text-3xl font-semibold">
                        <button onclick="addBulkToCart()" 
                                class="mt-4 w-full bg-amber-400 hover:bg-amber-300 text-black font-semibold h-12 rounded-3xl">
                            Yêu cầu báo giá sỉ
                        </button>
                    </div>
                    
                    <div class="flex gap-4">
                        <button onclick="addCurrentProductToCart()" 
                                class="flex-1 bg-cyan-400 text-black h-14 rounded-3xl text-lg font-semibold flex items-center justify-center gap-3">
                            <i class="fas fa-cart-plus"></i>
                            Thêm vào giỏ hàng
                        </button>
                        <button onclick="hideModal()" 
                                class="flex-1 border border-white/30 hover:bg-white/10 h-14 rounded-3xl text-lg font-semibold">
                            Đóng
                        </button>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- CART MODAL -->
    <div id="cart-modal" onclick="if(event.target.id==='cart-modal')hideCart()" 
         class="hidden fixed inset-0 bg-black/70 z-[9999] flex items-end md:items-center justify-center p-4">
        <div onclick="event.stopImmediatePropagation()" 
             class="modal bg-gray-900 w-full max-w-lg rounded-3xl">
            <div class="p-6 border-b border-white/10 flex justify-between items-center">
                <h3 class="text-2xl font-semibold">Giỏ hàng (<span id="cart-items-count">0</span>)</h3>
                <i onclick="hideCart()" class="fas fa-times text-2xl cursor-pointer"></i>
            </div>
            
            <div id="cart-items" class="max-h-[420px] overflow-auto p-6 space-y-6">
                <!-- JS renders cart items -->
            </div>
            
            <div class="p-6 border-t border-white/10">
                <div class="flex justify-between text-xl mb-6">
                    <span>Tổng tiền:</span>
                    <span id="cart-total" class="font-bold text-cyan-400">0 ₫</span>
                </div>
                
                <button onclick="checkout()" 
                        class="w-full bg-gradient-to-r from-cyan-400 to-blue-500 text-black h-16 rounded-3xl text-2xl font-semibold flex items-center justify-center gap-4">
                    <span>Thanh toán ngay</span>
                    <i class="fas fa-credit-card"></i>
                </button>
                
                <div onclick="hideCart()" class="text-center text-gray-400 text-sm mt-6 cursor-pointer">Tiếp tục mua sắm</div>
            </div>
        </div>
    </div>

    <!-- USER / ROLE MODAL -->
    <div id="user-modal" onclick="if(event.target.id==='user-modal')hideUserModal()" 
         class="hidden fixed inset-0 bg-black/70 z-[9999] flex items-center justify-center p-6">
        <div onclick="event.stopImmediatePropagation()" class="modal bg-gray-900 w-full max-w-md rounded-3xl p-8">
            <h2 class="text-3xl font-semibold mb-6">Tài khoản của bạn</h2>
            
            <div class="flex items-center gap-4 mb-8">
                <div class="text-7xl">👤</div>
                <div>
                    <div id="modal-user-name" class="text-2xl font-semibold">Khách hàng</div>
                    <div id="modal-user-type" class="text-cyan-400"></div>
                </div>
            </div>
            
            <div class="space-y-3 mb-8">
                <div onclick="switchRole()" class="flex justify-between items-center border border-white/10 hover:border-cyan-400 p-4 rounded-3xl cursor-pointer">
                    <div class="flex items-center gap-4">
                        <i class="fas fa-exchange-alt text-xl"></i>
                        <div>
                            <div class="font-medium">Chuyển đổi loại tài khoản</div>
                            <div class="text-sm text-gray-400">B2C ↔ B2B</div>
                        </div>
                    </div>
                    <i class="fas fa-chevron-right"></i>
                </div>
                
                <div class="flex justify-between items-center border border-white/10 hover:border-cyan-400 p-4 rounded-3xl cursor-pointer">
                    <div class="flex items-center gap-4">
                        <i class="fas fa-history text-xl"></i>
                        <div>
                            <div class="font-medium">Lịch sử đơn hàng</div>
                        </div>
                    </div>
                    <i onclick="hideUserModal();navigateTo('orders')" class="fas fa-chevron-right"></i>
                </div>
                
                <div onclick="logout()" class="flex justify-between items-center border border-white/10 hover:border-red-400 p-4 rounded-3xl cursor-pointer text-red-400">
                    <div class="flex items-center gap-4">
                        <i class="fas fa-sign-out-alt text-xl"></i>
                        <div class="font-medium">Đăng xuất</div>
                    </div>
                </div>
            </div>
            
            <button onclick="hideUserModal()" class="w-full py-4 text-gray-400">Đóng</button>
        </div>
    </div>

    <!-- B2B QUOTE MODAL -->
    <div id="quote-modal" onclick="if(event.target.id==='quote-modal')hideQuoteModal()" 
         class="hidden fixed inset-0 bg-black/70 z-[9999] flex items-center justify-center p-6">
        <div onclick="event.stopImmediatePropagation()" class="modal bg-gray-900 max-w-lg w-full rounded-3xl p-8">
            <h2 class="text-3xl font-semibold mb-2">Yêu cầu báo giá B2B</h2>
            <p class="text-gray-400 mb-8">Nhập thông tin để đội ngũ IMEX liên hệ báo giá sỉ ngay hôm nay</p>
            
            <div class="space-y-6">
                <div>
                    <label class="text-sm text-gray-400 block mb-2">Tên công ty / Doanh nghiệp</label>
                    <input id="company-name" type="text" value="Công ty TNHH ABC Electronics" 
                           class="w-full h-12 bg-white/10 border border-white/10 rounded-3xl px-6">
                </div>
                <div class="grid grid-cols-2 gap-4">
                    <div>
                        <label class="text-sm text-gray-400 block mb-2">Số điện thoại</label>
                        <input type="tel" value="0987 654 321" class="w-full h-12 bg-white/10 border border-white/10 rounded-3xl px-6">
                    </div>
                    <div>
                        <label class="text-sm text-gray-400 block mb-2">Email</label>
                        <input type="email" value="sales@abc.vn" class="w-full h-12 bg-white/10 border border-white/10 rounded-3xl px-6">
                    </div>
                </div>
                <div>
                    <label class="text-sm text-gray-400 block mb-2">Sản phẩm quan tâm</label>
                    <textarea id="quote-products" rows="3" class="w-full bg-white/10 border border-white/10 rounded-3xl px-6 py-4">iPhone 16 Pro Max x 50 chiếc, AirPods Pro x 100 chiếc</textarea>
                </div>
            </div>
            
            <button onclick="submitQuote()" 
                    class="mt-8 w-full bg-gradient-to-r from-amber-400 to-yellow-400 text-black h-14 rounded-3xl font-semibold text-lg">
                Gửi yêu cầu báo giá ngay
            </button>
            <p class="text-center text-xs text-gray-400 mt-6">Chúng tôi sẽ liên hệ trong vòng 30 phút trong giờ hành chính</p>
        </div>
    </div>

    <footer class="bg-black border-t border-white/10 py-8 text-center text-xs text-gray-400">
        <div class="max-w-7xl mx-auto px-6">
            © 2026 IMEX Vietnam • Nền tảng Thương mại điện tử thiết bị di động B2B &amp; B2C<br>
            Nhập khẩu trực tiếp • Xuất khẩu quốc tế • Hỗ trợ logistics toàn cầu
        </div>
    </footer>

    <script>
        // ================== GLOBAL VARIABLES ==================
        let currentRole = 'B2C' // 'B2C' or 'B2B'
        let currentUser = { name: 'Nguyễn Văn A', type: 'B2C' }
        
        let cart = JSON.parse(localStorage.getItem('imex_cart')) || []
        
        let products = [
            {
                id: 1,
                name: "iPhone 16 Pro Max 256GB",
                category: "dien-thoai",
                price: 32990000,
                originalPrice: 35990000,
                description: "Chip A18 Pro, camera 48MP, Titanium. Nhập khẩu Mỹ chính hãng.",
                emoji: "📱",
                stock: 124
            },
            {
                id: 2,
                name: "Samsung Galaxy S25 Ultra",
                category: "dien-thoai",
                price: 28990000,
                originalPrice: 31990000,
                description: "Màn hình Dynamic AMOLED 2X 6.8 inch, bút S Pen. Xuất xứ Hàn Quốc.",
                emoji: "📱",
                stock: 87
            },
            {
                id: 3,
                name: "MacBook Air M3 13 inch",
                category: "may-tinh",
                price: 28990000,
                originalPrice: 32990000,
                description: "Chip Apple M3, pin 18 giờ. Nhập khẩu trực tiếp từ Mỹ.",
                emoji: "💻",
                stock: 43
            },
            {
                id: 4,
                name: "iPad Pro M4 11 inch WiFi",
                category: "may-tinh-bang",
                price: 22990000,
                originalPrice: 24990000,
                description: "Màn hình Ultra Retina XDR, chip M4 siêu mạnh.",
                emoji: "📟",
                stock: 66
            },
            {
                id: 5,
                name: "AirPods Pro 2 (2024)",
                category: "tai-nghe",
                price: 5990000,
                originalPrice: 6990000,
                description: "Âm thanh không gian, chống ồn chủ động. Nhập khẩu Apple Store.",
                emoji: "🎧",
                stock: 312
            },
            {
                id: 6,
                name: "Sony WH-1000XM5",
                category: "tai-nghe",
                price: 7990000,
                originalPrice: 8990000,
                description: "Tai nghe chống ồn tốt nhất thế giới 2025.",
                emoji: "🎧",
                stock: 54
            },
            {
                id: 7,
                name: "Nintendo Switch OLED",
                category: "may-choi-game",
                price: 7990000,
                originalPrice: 8990000,
                description: "Màn hình OLED 7 inch, chơi game cầm tay & TV.",
                emoji: "🎮",
                stock: 92
            },
            {
                id: 8,
                name: "Steam Deck OLED 512GB",
                category: "may-choi-game",
                price: 13990000,
                originalPrice: 15990000,
                description: "Máy chơi game PC cầm tay Valve. Nhập khẩu Châu Âu.",
                emoji: "🎮",
                stock: 31
            },
            {
                id: 9,
                name: "Dell XPS 14 2025",
                category: "may-tinh",
                price: 44990000,
                originalPrice: 49990000,
                description: "Laptop cao cấp Intel Ultra 7, màn hình 3.2K OLED.",
                emoji: "💻",
                stock: 19
            },
            {
                id: 10,
                name: "Galaxy Tab S10 Ultra",
                category: "may-tinh-bang",
                price: 23990000,
                originalPrice: 26990000,
                description: "Màn hình 14.6 inch, bút S Pen đi kèm.",
                emoji: "📟",
                stock: 28
            }
        ]
        
        let orders = JSON.parse(localStorage.getItem('imex_orders')) || [
            {
                id: "IMX-20250401-7843",
                date: "2025-04-01",
                status: "Đã giao",
                total: 68980000,
                items: ["iPhone 16 Pro Max", "AirPods Pro 2"]
            }
        ]
        
        let currentProduct = null
        
        // ================== TAILWIND CONFIG ==================
        function initTailwind() {
            tailwind.config = {
                content: [],
                theme: {
                    extend: {}
                }
            }
        }
        
        // ================== UTILITY FUNCTIONS ==================
        function formatPrice(price) {
            return new Intl.NumberFormat('vi-VN').format(price) + ' ₫'
        }
        
        function getB2BPrice(price) {
            return Math.round(price * 0.78) // Giá sỉ B2B giảm ~22%
        }
        
        function saveCart() {
            localStorage.setItem('imex_cart', JSON.stringify(cart))
        }
        
        function saveOrders() {
            localStorage.setItem('imex_orders', JSON.stringify(orders))
        }
        
        // ================== RENDER FUNCTIONS ==================
        function renderFeatured() {
            const container = document.getElementById('featured-products')
            container.innerHTML = ''
            
            const featured = products.slice(0, 6)
            
            featured.forEach(product => {
                const card = document.createElement('div')
                card.className = `product-card bg-white/5 border border-white/10 rounded-3xl p-4 cursor-pointer`
                card.innerHTML = `
                    <div class="text-6xl mb-6 text-center">${product.emoji}</div>
                    <h4 class="font-semibold text-base mb-1 line-clamp-2">${product.name}</h4>
                    <div class="flex justify-between items-baseline mt-4">
                        <div class="text-cyan-400 font-bold">${formatPrice(currentRole === 'B2B' ? getB2BPrice(product.price) : product.price)}</div>
                        ${currentRole === 'B2B' ? `<span class="text-[10px] bg-amber-400 text-black px-2 rounded">SỈ</span>` : ''}
                    </div>
                `
                card.onclick = () => showProductModal(product)
                container.appendChild(card)
            })
        }
        
        function renderProductGrid(filteredProducts) {
            const grid = document.getElementById('product-grid')
            grid.innerHTML = ''
            
            if (filteredProducts.length === 0) {
                grid.innerHTML = `<div class="col-span-full text-center py-16 text-gray-400">Không tìm thấy sản phẩm nào 😢</div>`
                return
            }
            
            document.getElementById('result-count').textContent = `${filteredProducts.length} sản phẩm`
            
            filteredProducts.forEach(product => {
                const priceToShow = currentRole === 'B2B' ? getB2BPrice(product.price) : product.price
                
                const cardHTML = `
                <div onclick="showProductModalFromGrid(${product.id})" class="product-card bg-white/5 border border-white/10 rounded-3xl overflow-hidden cursor-pointer">
                    <div class="h-40 bg-gradient-to-br from-gray-800 to-black flex items-center justify-center text-8xl border-b border-white/10">
                        ${product.emoji}
                    </div>
                    <div class="p-4">
                        <div class="text-xs text-gray-400 uppercase">${product.category}</div>
                        <h4 class="font-semibold text-lg leading-tight mb-3 line-clamp-2">${product.name}</h4>
                        
                        <div class="flex items-baseline justify-between">
                            <div>
                                <span class="font-bold text-2xl text-cyan-400">${formatPrice(priceToShow)}</span>
                            </div>
                            ${currentRole === 'B2B' ? `<span class="text-amber-400 text-xs font-medium flex items-center"><i class="fas fa-tags mr-1"></i>B2B</span>` : ''}
                        </div>
                        
                        <button onclick="event.stopImmediatePropagation();quickAddToCart(${product.id});" 
                                class="mt-4 w-full text-xs border border-cyan-400 text-cyan-400 hover:bg-cyan-400 hover:text-black rounded-3xl py-3 font-medium">
                            THÊM VÀO GIỎ
                        </button>
                    </div>
                </div>`
                
                grid.innerHTML += cardHTML
            })
        }
        
        function renderCart() {
            const container = document.getElementById('cart-items')
            container.innerHTML = ''
            
            if (cart.length === 0) {
                container.innerHTML = `<div class="text-center py-12 text-gray-400">Giỏ hàng trống<br><span class="text-6xl mt-6 block">🛒</span></div>`
                document.getElementById('cart-items-count').textContent = '0'
                document.getElementById('cart-total').textContent = '0 ₫'
                return
            }
            
            let total = 0
            
            cart.forEach((item, index) => {
                const price = currentRole === 'B2B' ? getB2BPrice(item.price) : item.price
                total += price * item.quantity
                
                const div = document.createElement('div')
                div.className = 'cart-item flex gap-4 border-b border-white/10 pb-6'
                div.innerHTML = `
                    <div class="text-4xl flex-shrink-0">${item.emoji}</div>
                    <div class="flex-1">
                        <div class="flex justify-between">
                            <h4 class="font-medium">${item.name}</h4>
                            <i onclick="removeFromCart(${index})" class="fas fa-trash text-red-400 cursor-pointer"></i>
                        </div>
                        <p class="text-xs text-gray-400">Số lượng: ${item.quantity}</p>
                        <div class="flex justify-between mt-2">
                            <span class="text-cyan-400 font-semibold">${formatPrice(price)}</span>
                            <span class="font-medium">${formatPrice(price * item.quantity)}</span>
                        </div>
                    </div>
                `
                container.appendChild(div)
            })
            
            document.getElementById('cart-items-count').textContent = cart.length
            document.getElementById('cart-total').innerHTML = `<span class="font-bold">${formatPrice(total)}</span>`
        }
        
        function renderOrders() {
            const container = document.getElementById('order-list')
            container.innerHTML = ''
            
            if (orders.length === 0) {
                container.innerHTML = `<p class="text-gray-400 text-center py-12">Chưa có đơn hàng nào</p>`
                return
            }
            
            orders.forEach(order => {
                const div = document.createElement('div')
                div.className = 'border border-white/10 rounded-3xl p-6'
                div.innerHTML = `
                <div class="flex justify-between mb-4">
                    <div>
                        <span class="font-mono text-cyan-400">${order.id}</span>
                    </div>
                    <div class="text-xs uppercase bg-green-400 text-black px-4 flex items-center rounded-3xl">${order.status}</div>
                </div>
                <div class="flex justify-between text-sm">
                    <div class="text-gray-400">${order.date}</div>
                    <div class="font-semibold">${formatPrice(order.total)}</div>
                </div>
                <div class="text-xs text-gray-400 mt-2">${order.items.join(', ')}</div>
                `
                container.appendChild(div)
            })
        }
        
        // ================== NAVIGATION ==================
        function navigateTo(section) {
            // Hide all sections
            document.querySelectorAll('.section').forEach(s => s.classList.add('hidden'))
            
            // Show target
            const target = document.getElementById(section + '-section')
            if (target) target.classList.remove('hidden')
            
            // Render specific data
            if (section === 'home') renderFeatured()
            if (section === 'products') filterProducts()
            if (section === 'orders') renderOrders()
        }
        
        // ================== MODALS ==================
        function showProductModal(product) {
            currentProduct = product
            
            document.getElementById('product-modal').classList.remove('hidden')
            document.getElementById('modal-image').innerHTML = `<span class="text-9xl">${product.emoji}</span>`
            document.getElementById('modal-name').textContent = product.name
            document.getElementById('modal-description').textContent = product.description
            document.getElementById('modal-category-badge').textContent = product.category.toUpperCase().replace('-', ' ')
            
            const priceEl = document.getElementById('modal-price')
            const originalEl = document.getElementById('modal-original-price')
            
            if (currentRole === 'B2B') {
                priceEl.innerHTML = `${formatPrice(getB2BPrice(product.price))} <span class="text-xs ml-2 bg-amber-400 text-black px-3 py-px rounded-3xl">GIÁ SỈ</span>`
                originalEl.innerHTML = formatPrice(product.price)
                document.getElementById('modal-role-label').innerHTML = 'B2B • Tiết kiệm 22%'
                document.getElementById('b2b-options').classList.remove('hidden')
                document.getElementById('b2b-quantity-label').textContent = 'Số lượng tối thiểu: 5'
            } else {
                priceEl.textContent = formatPrice(product.price)
                originalEl.innerHTML = formatPrice(product.originalPrice)
                document.getElementById('modal-role-label').innerHTML = ''
                document.getElementById('b2b-options').classList.add('hidden')
            }
        }
        
        function showProductModalFromGrid(id) {
            const product = products.find(p => p.id === id)
            if (product) showProductModal(product)
        }
        
        function hideModal() {
            document.getElementById('product-modal').classList.add('hidden')
            currentProduct = null
        }
        
        function addCurrentProductToCart() {
            if (!currentProduct) return
            addToCart(currentProduct)
            hideModal()
        }
        
        function addBulkToCart() {
            if (!currentProduct) return
            const qty = parseInt(document.getElementById('bulk-quantity').value) || 10
            cart.push({
                ...currentProduct,
                quantity: qty,
                isB2B: true
            })
            saveCart()
            updateCartCount()
            hideModal()
            showCart()
            alert('✅ Yêu cầu sỉ đã được thêm vào giỏ hàng. Đội ngũ IMEX sẽ liên hệ báo giá chính xác trong 30 phút!')
        }
        
        function showCart() {
            renderCart()
            document.getElementById('cart-modal').classList.remove('hidden')
        }
        
        function hideCart() {
            document.getElementById('cart-modal').classList.add('hidden')
        }
        
        function showUserModal() {
            document.getElementById('modal-user-name').textContent = currentUser.name
            document.getElementById('modal-user-type').innerHTML = `
                <span class="px-4 py-1 bg-cyan-400 text-black rounded-3xl text-sm">${currentRole}</span>
            `
            document.getElementById('user-modal').classList.remove('hidden')
        }
        
        function hideUserModal() {
            document.getElementById('user-modal').classList.add('hidden')
        }
        
        function showQuoteModal() {
            document.getElementById('quote-modal').classList.remove('hidden')
        }
        
        function hideQuoteModal() {
            document.getElementById('quote-modal').classList.add('hidden')
        }
        
        function submitQuote() {
            hideQuoteModal()
            alert('✅ Yêu cầu báo giá B2B đã được gửi thành công!\nĐội ngũ IMEX sẽ liên hệ trong vòng 30 phút qua số điện thoại/email bạn cung cấp.')
            // Fake order creation
            setTimeout(() => {
                orders.unshift({
                    id: `IMX-B2B-${Date.now().toString().slice(-8)}`,
                    date: new Date().toISOString().slice(0,10),
                    status: "Đang xử lý báo giá",
                    total: 0,
                    items: ["Yêu cầu báo giá sỉ"]
                })
                saveOrders()
            }, 800)
        }
        
        // ================== CART LOGIC ==================
        function addToCart(product) {
            const existing = cart.find(item => item.id === product.id)
            if (existing) {
                existing.quantity = (existing.quantity || 1) + 1
            } else {
                cart.push({
                    ...product,
                    quantity: 1
                })
            }
            saveCart()
            updateCartCount()
            // Toast
            const toast = document.createElement('div')
            toast.style.cssText = 'position:fixed; bottom:20px; right:20px; background:#00d4ff; color:#000; padding:16px 24px; border-radius:9999px; font-weight:600; box-shadow: 0 10px 15px -3px rgb(0 212 255);'
            toast.textContent = '✅ Đã thêm vào giỏ hàng'
            document.body.appendChild(toast)
            setTimeout(() => toast.remove(), 2500)
        }
        
        function quickAddToCart(id) {
            const product = products.find(p => p.id === id)
            if (product) {
                event.stopImmediatePropagation()
                addToCart(product)
            }
        }
        
        function removeFromCart(index) {
            cart.splice(index, 1)
            saveCart()
            renderCart()
            updateCartCount()
        }
        
        function updateCartCount() {
            document.getElementById('cart-count').textContent = cart.length
        }
        
        function checkout() {
            if (cart.length === 0) return
            
            let total = 0
            cart.forEach(item => {
                const price = currentRole === 'B2B' ? getB2BPrice(item.price) : item.price
                total += price * (item.quantity || 1)
            })
            
            const newOrder = {
                id: `IMX-${new Date().getFullYear()}${(new Date().getMonth()+1).toString().padStart(2,'0')}${new Date().getDate().toString().padStart(2,'0')}-${Math.floor(1000 + Math.random() * 9000)}`,
                date: new Date().toISOString().slice(0,10),
                status: currentRole === 'B2B' ? 'Đang xử lý B2B' : 'Đã xác nhận',
                total: total,
                items: cart.map(i => i.name)
            }
            
            orders.unshift(newOrder)
            saveOrders()
            
            hideCart()
            cart = []
            saveCart()
            updateCartCount()
            
            alert(`🎉 Đặt hàng thành công!\nMã đơn: ${newOrder.id}\nTổng tiền: ${formatPrice(total)}\nCảm ơn bạn đã mua sắm tại IMEX!`)
            
            navigateTo('orders')
        }
        
        // ================== FILTER & SEARCH ==================
        function filterProducts() {
            const searchTerm = document.getElementById('search-input').value.toLowerCase().trim()
            const category = document.getElementById('category-filter').value
            const minPrice = parseInt(document.getElementById('price-min').value) || 0
            const maxPrice = parseInt(document.getElementById('price-max').value) || Infinity
            
            let filtered = products
            
            if (searchTerm) {
                filtered = filtered.filter(p => 
                    p.name.toLowerCase().includes(searchTerm)
                )
            }
            
            if (category) {
                filtered = filtered.filter(p => p.category === category)
            }
            
            // Price filter (use original price for filtering)
            filtered = filtered.filter(p => {
                const price = p.price
                return price >= minPrice * 1000000 && price <= maxPrice * 1000000
            })
            
            renderProductGrid(filtered)
        }
        
        function resetFilters() {
            document.getElementById('search-input').value = ''
            document.getElementById('category-filter').value = ''
            document.getElementById('price-min').value = ''
            document.getElementById('price-max').value = ''
            filterProducts()
        }
        
        function selectCategory(cat) {
            navigateTo('products')
            document.getElementById('category-filter').value = cat
            filterProducts()
        }
        
        // ================== ROLE SWITCH B2B ↔ B2C ==================
        function switchRole() {
            currentRole = currentRole === 'B2C' ? 'B2B' : 'B2C'
            currentUser.type = currentRole
            
            // Update UI
            document.getElementById('user-type-badge').textContent = currentRole
            document.getElementById('user-name').textContent = currentRole === 'B2B' ? 'Doanh nghiệp ABC' : 'Nguyễn Văn A'
            
            document.getElementById('current-role-filter').textContent = `Chế độ: ${currentRole}`
            
            // Re-render current page
            const activeSection = document.querySelector('.section:not(.hidden)')
            if (activeSection) {
                const sectionId = activeSection.id.replace('-section', '')
                if (sectionId === 'home') renderFeatured()
                if (sectionId === 'products') filterProducts()
            }
            
            hideUserModal()
            
            // Toast
            const message = currentRole === 'B2B' 
                ? '✅ Bạn đã chuyển sang chế độ B2B - Giá sỉ được kích hoạt!' 
                : '✅ Đã chuyển về chế độ B2C - Giá bán lẻ'
            alert(message)
        }
        
        function logout() {
            hideUserModal()
            alert('👋 Đã đăng xuất. Cảm ơn bạn đã sử dụng IMEX!')
            // In real app would clear session
        }
        
        // ================== MOBILE MENU ==================
        function toggleMobileMenu() {
            const menu = document.getElementById('mobile-menu')
            menu.classList.toggle('hidden')
        }
        
        // ================== MAIN INIT ==================
        function initializeIMEX() {
            initTailwind()
            updateCartCount()
            renderFeatured()
            
            console.log('%c🚀 IMEX E-commerce Platform đã khởi chạy thành công!', 'background:#00d4ff;color:#000;padding:2px 6px;border-radius:4px;font-weight:bold')
            console.log('B2B & B2C ready • Sản phẩm thiết bị di động • Import-Export')
            
            // Demo data info
            console.log('💡 Gợi ý: Thử chuyển sang B2B để thấy giá sỉ khác biệt!')
        }
        
        // Khởi chạy khi trang load
        window.onload = initializeIMEX
    </script>
</body>
</html>
