<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>GeekTech - Loja de Eletrônicos e Produtos Geeks</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        /* Custom CSS for animations and effects */
        .product-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.1);
        }
        
        .discount-badge {
            animation: pulse 2s infinite;
        }
        
        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }
        
        .hero-image {
            background-image: linear-gradient(rgba(0, 0, 0, 0.5), rgba(0, 0, 0, 0.5)), url('https://images.unsplash.com/photo-1518770660439-4636190af475?ixlib=rb-4.0.3');
            background-size: cover;
            background-position: center;
        }
        
        .category-card:hover .category-icon {
            transform: rotate(10deg) scale(1.1);
        }
    </style>
</head>
<body class="bg-gray-50 font-sans">
    <!-- Header/Navbar -->
    <header class="bg-indigo-900 text-white sticky top-0 z-50 shadow-lg">
        <div class="container mx-auto px-4 py-3 flex justify-between items-center">
            <div class="flex items-center space-x-2">
                <i class="fas fa-laptop-code text-2xl text-indigo-300"></i>
                <h1 class="text-2xl font-bold">Geek<span class="text-indigo-300">Tech</span></h1>
            </div>
            
            <div class="hidden md:flex space-x-6">
                <a href="#" class="hover:text-indigo-300 transition">Início</a>
                <a href="#" class="hover:text-indigo-300 transition">Produtos</a>
                <a href="#" class="hover:text-indigo-300 transition">Ofertas</a>
                <a href="#" class="hover:text-indigo-300 transition">Sobre Nós</a>
                <a href="#" class="hover:text-indigo-300 transition">Contato</a>
            </div>
            
            <div class="flex items-center space-x-4">
                <button class="relative">
                    <i class="fas fa-shopping-cart text-xl"></i>
                    <span class="absolute -top-2 -right-2 bg-red-500 text-white text-xs rounded-full h-5 w-5 flex items-center justify-center">3</span>
                </button>
                <button class="hidden md:block bg-indigo-600 hover:bg-indigo-700 px-4 py-2 rounded-lg transition">Minha Conta</button>
                <button class="md:hidden text-2xl" id="mobile-menu-button">
                    <i class="fas fa-bars"></i>
                </button>
            </div>
        </div>
        
        <!-- Mobile Menu -->
        <div class="md:hidden hidden bg-indigo-800" id="mobile-menu">
            <div class="container mx-auto px-4 py-3 flex flex-col space-y-3">
                <a href="#" class="hover:text-indigo-300 transition py-2 border-b border-indigo-700">Início</a>
                <a href="#" class="hover:text-indigo-300 transition py-2 border-b border-indigo-700">Produtos</a>
                <a href="#" class="hover:text-indigo-300 transition py-2 border-b border-indigo-700">Ofertas</a>
                <a href="#" class="hover:text-indigo-300 transition py-2 border-b border-indigo-700">Sobre Nós</a>
                <a href="#" class="hover:text-indigo-300 transition py-2">Contato</a>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero-image text-white py-20 md:py-32">
        <div class="container mx-auto px-4 text-center">
            <h1 class="text-4xl md:text-6xl font-bold mb-4">Tecnologia e Geek Culture</h1>
            <p class="text-xl md:text-2xl mb-8 max-w-2xl mx-auto">Os melhores produtos eletrônicos e itens geeks para você!</p>
            <div class="flex flex-col sm:flex-row justify-center gap-4">
                <button class="bg-indigo-600 hover:bg-indigo-700 px-6 py-3 rounded-lg text-lg font-medium transition">Comprar Agora</button>
                <button class="bg-white text-indigo-900 hover:bg-gray-100 px-6 py-3 rounded-lg text-lg font-medium transition">Ver Ofertas</button>
            </div>
        </div>
    </section>

    <!-- Features Section -->
    <section class="py-12 bg-white">
        <div class="container mx-auto px-4">
            <div class="grid grid-cols-1 md:grid-cols-4 gap-6">
                <div class="flex items-center space-x-3 p-4 bg-gray-50 rounded-lg">
                    <i class="fas fa-shipping-fast text-3xl text-indigo-600"></i>
                    <div>
                        <h3 class="font-bold">Frete Grátis</h3>
                        <p class="text-sm text-gray-600">Acima de R$ 200</p>
                    </div>
                </div>
                <div class="flex items-center space-x-3 p-4 bg-gray-50 rounded-lg">
                    <i class="fas fa-undo-alt text-3xl text-indigo-600"></i>
                    <div>
                        <h3 class="font-bold">Devolução</h3>
                        <p class="text-sm text-gray-600">30 dias garantidos</p>
                    </div>
                </div>
                <div class="flex items-center space-x-3 p-4 bg-gray-50 rounded-lg">
                    <i class="fas fa-lock text-3xl text-indigo-600"></i>
                    <div>
                        <h3 class="font-bold">Pagamento Seguro</h3>
                        <p class="text-sm text-gray-600">100% protegido</p>
                    </div>
                </div>
                <div class="flex items-center space-x-3 p-4 bg-gray-50 rounded-lg">
                    <i class="fas fa-headset text-3xl text-indigo-600"></i>
                    <div>
                        <h3 class="font-bold">Suporte 24/7</h3>
                        <p class="text-sm text-gray-600">Atendimento especializado</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Categories Section -->
    <section class="py-12 bg-gray-50">
        <div class="container mx-auto px-4">
            <h2 class="text-3xl font-bold text-center mb-12">Nossas Categorias</h2>
            
            <div class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-6 gap-6">
                <a href="#" class="category-card bg-white p-6 rounded-lg shadow-sm text-center hover:shadow-md transition cursor-pointer">
                    <div class="category-icon bg-indigo-100 w-16 h-16 mx-auto rounded-full flex items-center justify-center mb-3 transition">
                        <i class="fas fa-laptop text-2xl text-indigo-600"></i>
                    </div>
                    <h3 class="font-medium">Informática</h3>
                </a>
                
                <a href="#" class="category-card bg-white p-6 rounded-lg shadow-sm text-center hover:shadow-md transition cursor-pointer">
                    <div class="category-icon bg-indigo-100 w-16 h-16 mx-auto rounded-full flex items-center justify-center mb-3 transition">
                        <i class="fas fa-clock text-2xl text-indigo-600"></i>
                    </div>
                    <h3 class="font-medium">Smartwatches</h3>
                </a>
                
                <a href="#" class="category-card bg-white p-6 rounded-lg shadow-sm text-center hover:shadow-md transition cursor-pointer">
                    <div class="category-icon bg-indigo-100 w-16 h-16 mx-auto rounded-full flex items-center justify-center mb-3 transition">
                        <i class="fas fa-headphones text-2xl text-indigo-600"></i>
                    </div>
                    <h3 class="font-medium">Fones de Ouvido</h3>
                </a>
                
                <a href="#" class="category-card bg-white p-6 rounded-lg shadow-sm text-center hover:shadow-md transition cursor-pointer">
                    <div class="category-icon bg-indigo-100 w-16 h-16 mx-auto rounded-full flex items-center justify-center mb-3 transition">
                        <i class="fas fa-mug-hot text-2xl text-indigo-600"></i>
                    </div>
                    <h3 class="font-medium">Canecas Térmicas</h3>
                </a>
                
                <a href="#" class="category-card bg-white p-6 rounded-lg shadow-sm text-center hover:shadow-md transition cursor-pointer">
                    <div class="category-icon bg-indigo-100 w-16 h-16 mx-auto rounded-full flex items-center justify-center mb-3 transition">
                        <i class="fas fa-bolt text-2xl text-indigo-600"></i>
                    </div>
                    <h3 class="font-medium">Carregadores</h3>
                </a>
                
                <a href="#" class="category-card bg-white p-6 rounded-lg shadow-sm text-center hover:shadow-md transition cursor-pointer">
                    <div class="category-icon bg-indigo-100 w-16 h-16 mx-auto rounded-full flex items-center justify-center mb-3 transition">
                        <i class="fas fa-lightbulb text-2xl text-indigo-600"></i>
                    </div>
                    <h3 class="font-medium">Luminárias</h3>
                </a>
            </div>
        </div>
    </section>

    <!-- Featured Products -->
    <section class="py-12 bg-white">
        <div class="container mx-auto px-4">
            <div class="flex justify-between items-center mb-8">
                <h2 class="text-3xl font-bold">Produtos em Destaque</h2>
                <a href="#" class="text-indigo-600 hover:text-indigo-800 font-medium">Ver Todos →</a>
            </div>
            
            <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-6">
                <!-- Product 1 -->
                <div class="product-card bg-white rounded-lg overflow-hidden shadow-md transition duration-300">
                    <div class="relative">
                        <img src="https://images.unsplash.com/photo-1520390138845-fd2d229dd553?ixlib=rb-4.0.3" alt="Smartwatch" class="w-full h-48 object-cover">
                        <div class="discount-badge absolute top-2 right-2 bg-red-500 text-white text-xs font-bold px-2 py-1 rounded-full">-20%</div>
                        <div class="absolute top-2 left-2 bg-indigo-600 text-white text-xs font-bold px-2 py-1 rounded-full">Novo</div>
                    </div>
                    <div class="p-4">
                        <div class="flex justify-between items-start">
                            <div>
                                <h3 class="font-bold text-lg">Smartwatch Pro X3</h3>
                                <p class="text-gray-600 text-sm">Monitor de saúde e notificações</p>
                            </div>
                            <div class="text-yellow-400">
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star-half-alt"></i>
                            </div>
                        </div>
                        <div class="mt-3 flex justify-between items-center">
                            <div>
                                <span class="text-gray-400 line-through text-sm">R$ 599,90</span>
                                <p class="font-bold text-indigo-600 text-xl">R$ 479,90</p>
                            </div>
                            <button class="bg-indigo-100 text-indigo-800 hover:bg-indigo-200 p-2 rounded-full transition">
                                <i class="fas fa-shopping-cart"></i>
                            </button>
                        </div>
                    </div>
                </div>
                
                <!-- Product 2 -->
                <div class="product-card bg-white rounded-lg overflow-hidden shadow-md transition duration-300">
                    <div class="relative">
                        <img src="https://images.unsplash.com/photo-1505740420928-5e560c06d30e?ixlib=rb-4.0.3" alt="Fones de Ouvido" class="w-full h-48 object-cover">
                        <div class="absolute top-2 left-2 bg-indigo-600 text-white text-xs font-bold px-2 py-1 rounded-full">Mais Vendido</div>
                    </div>
                    <div class="p-4">
                        <div class="flex justify-between items-start">
                            <div>
                                <h3 class="font-bold text-lg">Fone Bluetooth Elite</h3>
                                <p class="text-gray-600 text-sm">Cancelamento de ruído</p>
                            </div>
                            <div class="text-yellow-400">
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="far fa-star"></i>
                            </div>
                        </div>
                        <div class="mt-3 flex justify-between items-center">
                            <div>
                                <p class="font-bold text-indigo-600 text-xl">R$ 349,90</p>
                            </div>
                            <button class="bg-indigo-100 text-indigo-800 hover:bg-indigo-200 p-2 rounded-full transition">
                                <i class="fas fa-shopping-cart"></i>
                            </button>
                        </div>
                    </div>
                </div>
                
                <!-- Product 3 -->
                <div class="product-card bg-white rounded-lg overflow-hidden shadow-md transition duration-300">
                    <div class="relative">
                        <img src="https://images.unsplash.com/photo-1600857544200-b2f666a9a2ec?ixlib=rb-4.0.3" alt="Caneca Térmica" class="w-full h-48 object-cover">
                    </div>
                    <div class="p-4">
                        <div class="flex justify-between items-start">
                            <div>
                                <h3 class="font-bold text-lg">Caneca Térmica Star Wars</h3>
                                <p class="text-gray-600 text-sm">Mantém por 12 horas</p>
                            </div>
                            <div class="text-yellow-400">
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                            </div>
                        </div>
                        <div class="mt-3 flex justify-between items-center">
                            <div>
                                <p class="font-bold text-indigo-600 text-xl">R$ 89,90</p>
                            </div>
                            <button class="bg-indigo-100 text-indigo-800 hover:bg-indigo-200 p-2 rounded-full transition">
                                <i class="fas fa-shopping-cart"></i>
                            </button>
                        </div>
                    </div>
                </div>
                
                <!-- Product 4 -->
                <div class="product-card bg-white rounded-lg overflow-hidden shadow-md transition duration-300">
                    <div class="relative">
                        <img src="https://images.unsplash.com/photo-1585771724684-38269d6639fd?ixlib=rb-4.0.3" alt="Carregador" class="w-full h-48 object-cover">
                        <div class="discount-badge absolute top-2 right-2 bg-red-500 text-white text-xs font-bold px-2 py-1 rounded-full">-15%</div>
                    </div>
                    <div class="p-4">
                        <div class="flex justify-between items-start">
                            <div>
                                <h3 class="font-bold text-lg">Carregador Turbo 65W</h3>
                                <p class="text-gray-600 text-sm">3 portas USB-C</p>
                            </div>
                            <div class="text-yellow-400">
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star-half-alt"></i>
                                <i class="far fa-star"></i>
                            </div>
                        </div>
                        <div class="mt-3 flex justify-between items-center">
                            <div>
                                <span class="text-gray-400 line-through text-sm">R$ 129,90</span>
                                <p class="font-bold text-indigo-600 text-xl">R$ 109,90</p>
                            </div>
                            <button class="bg-indigo-100 text-indigo-800 hover:bg-indigo-200 p-2 rounded-full transition">
                                <i class="fas fa-shopping-cart"></i>
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Special Offer Banner -->
    <section class="py-12 bg-gradient-to-r from-indigo-600 to-purple-600 text-white">
        <div class="container mx-auto px-4 text-center">
            <h2 class="text-3xl md:text-4xl font-bold mb-4">Oferta Especial de Verão!</h2>
            <p class="text-xl mb-6 max-w-2xl mx-auto">Até 40% de desconto em produtos selecionados. Aproveite essa promoção por tempo limitado!</p>
            <div class="flex items-center justify-center space-x-4 mb-8">
                <div class="bg-white bg-opacity-20 rounded-lg p-2 text-center w-16">
                    <div class="text-2xl font-bold" id="days">00</div>
                    <div class="text-xs">Dias</div>
                </div>
                <div class="bg-white bg-opacity-20 rounded-lg p-2 text-center w-16">
                    <div class="text-2xl font-bold" id="hours">00</div>
                    <div class="text-xs">Horas</div>
                </div>
                <div class="bg-white bg-opacity-20 rounded-lg p-2 text-center w-16">
                    <div class="text-2xl font-bold" id="minutes">00</div>
                    <div class="text-xs">Minutos</div>
                </div>
                <div class="bg-white bg-opacity-20 rounded-lg p-2 text-center w-16">
                    <div class="text-2xl font-bold" id="seconds">00</div>
                    <div class="text-xs">Segundos</div>
                </div>
            </div>
            <button class="bg-white text-indigo-800 hover:bg-gray-100 px-8 py-3 rounded-lg text-lg font-medium transition">Comprar Agora</button>
        </div>
    </section>

    <!-- Testimonials -->
    <section class="py-12 bg-gray-50">
        <div class="container mx-auto px-4">
            <h2 class="text-3xl font-bold text-center mb-12">O Que Nossos Clientes Dizem</h2>
            
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <div class="bg-white p-6 rounded-lg shadow-sm">
                    <div class="flex items-center mb-4">
                        <div class="text-yellow-400 mr-2">
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                        </div>
                    </div>
                    <p class="text-gray-600 mb-4">"Comprei um smartwatch e chegou antes do prazo! O produto é excelente e o atendimento foi impecável. Recomendo!"</p>
                    <div class="flex items-center">
                        <img src="https://randomuser.me/api/portraits/women/44.jpg" alt="Cliente" class="w-10 h-10 rounded-full mr-3">
                        <div>
                            <h4 class="font-bold">Ana Silva</h4>
                            <p class="text-sm text-gray-500">São Paulo, SP</p>
                        </div>
                    </div>
                </div>
                
                <div class="bg-white p-6 rounded-lg shadow-sm">
                    <div class="flex items-center mb-4">
                        <div class="text-yellow-400 mr-2">
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star-half-alt"></i>
                        </div>
                    </div>
                    <p class="text-gray-600 mb-4">"Adorei minha caneca térmica personalizada! A qualidade é excelente e mantém o café quente por horas. Já comprei mais duas de presente!"</p>
                    <div class="flex items-center">
                        <img src="https://randomuser.me/api/portraits/men/32.jpg" alt="Cliente" class="w-10 h-10 rounded-full mr-3">
                        <div>
                            <h4 class="font-bold">Carlos Oliveira</h4>
                            <p class="text-sm text-gray-500">Belo Horizonte, MG</p>
                        </div>
                    </div>
                </div>
                
                <div class="bg-white p-6 rounded-lg shadow-sm">
                    <div class="flex items-center mb-4">
                        <div class="text-yellow-400 mr-2">
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                        </div>
                    </div>
                    <p class="text-gray-600 mb-4">"Os fones de ouvido são incríveis! O cancelamento de ruído funciona perfeitamente. Melhor compra que fiz este ano!"</p>
                    <div class="flex items-center">
                        <img src="https://randomuser.me/api/portraits/women/68.jpg" alt="Cliente" class="w-10 h-10 rounded-full mr-3">
                        <div>
                            <h4 class="font-bold">Juliana Santos</h4>
                            <p class="text-sm text-gray-500">Rio de Janeiro, RJ</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Newsletter -->
    <section class="py-12 bg-indigo-900 text-white">
        <div class="container mx-auto px-4 text-center">
            <h2 class="text-3xl font-bold mb-4">Assine Nossa Newsletter</h2>
            <p class="text-xl mb-8 max-w-2xl mx-auto">Receba ofertas exclusivas e novidades sobre nossos produtos diretamente no seu e-mail.</p>
            
            <form class="max-w-md mx-auto flex">
                <input type="email" placeholder="Seu melhor e-mail" class="flex-grow px-4 py-3 rounded-l-lg focus:outline-none text-gray-900">
                <button type="submit" class="bg-indigo-600 hover:bg-indigo-700 px-6 py-3 rounded-r-lg font-medium transition">Assinar</button>
            </form>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-900 text-gray-300 py-12">
        <div class="container mx-auto px-4">
            <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
                <div>
                    <div class="flex items-center space-x-2 mb-4">
                        <i class="fas fa-laptop-code text-2xl text-indigo-400"></i>
                        <h3 class="text-2xl font-bold text-white">Geek<span class="text-indigo-400">Tech</span></h3>
                    </div>
                    <p class="mb-4">A melhor loja de produtos eletrônicos e itens geeks do Brasil.</p>
                    <div class="flex space-x-4">
                        <a href="#" class="text-gray-400 hover:text-white transition"><i class="fab fa-facebook-f"></i></a>
                        <a href="#" class="text-gray-400 hover:text-white transition"><i class="fab fa-twitter"></i></a>
                        <a href="#" class="text-gray-400 hover:text-white transition"><i class="fab fa-instagram"></i></a>
                        <a href="#" class="text-gray-400 hover:text-white transition"><i class="fab fa-youtube"></i></a>
                    </div>
                </div>
                
                <div>
                    <h4 class="text-white font-bold text-lg mb-4">Links Úteis</h4>
                    <ul class="space-y-2">
                        <li><a href="#" class="hover:text-white transition">Sobre Nós</a></li>
                        <li><a href="#" class="hover:text-white transition">Nossas Lojas</a></li>
                        <li><a href="#" class="hover:text-white transition">Blog</a></li>
                        <li><a href="#" class="hover:text-white transition">Trabalhe Conosco</a></li>
                        <li><a href="#" class="hover:text-white transition">Termos de Serviço</a></li>
                    </ul>
                </div>
                
                <div>
                    <h4 class="text-white font-bold text-lg mb-4">Ajuda</h4>
                    <ul class="space-y-2">
                        <li><a href="#" class="hover:text-white transition">Central de Ajuda</a></li>
                        <li><a href="#" class="hover:text-white transition">Rastrear Pedido</a></li>
                        <li><a href="#" class="hover:text-white transition">Política de Devolução</a></li>
                        <li><a href="#" class="hover:text-white transition">Formas de Pagamento</a></li>
                        <li><a href="#" class="hover:text-white transition">FAQ</a></li>
                    </ul>
                </div>
                
                <div>
                    <h4 class="text-white font-bold text-lg mb-4">Contato</h4>
                    <ul class="space-y-2">
                        <li class="flex items-center">
                            <i class="fas fa-map-marker-alt mr-2 text-indigo-400"></i>
                            <span>Av. Paulista, 1000 - São Paulo, SP</span>
                        </li>
                        <li class="flex items-center">
                            <i class="fas fa-phone-alt mr-2 text-indigo-400"></i>
                            <span>(11) 4002-8922</span>
                        </li>
                        <li class="flex items-center">
                            <i class="fas fa-envelope mr-2 text-indigo-400"></i>
                            <span>contato@geektech.com.br</span>
                        </li>
                        <li class="flex items-center">
                            <i class="fas fa-clock mr-2 text-indigo-400"></i>
                            <span>Seg-Sex: 9h às 18h</span>
                        </li>
                    </ul>
                </div>
            </div>
            
            <div class="border-t border-gray-800 mt-12 pt-8 text-center">
                <p>&copy; 2023 GeekTech. Todos os direitos reservados.</p>
            </div>
        </div>
    </footer>

    <script>
        // Mobile Menu Toggle
        const mobileMenuButton = document.getElementById('mobile-menu-button');
        const mobileMenu = document.getElementById('mobile-menu');
        
        mobileMenuButton.addEventListener('click', () => {
            mobileMenu.classList.toggle('hidden');
        });
        
        // Countdown Timer
        function updateCountdown() {
            const now = new Date();
            const endDate = new Date(now.getTime() + 7 * 24 * 60 * 60 * 1000); // 7 days from now
            
            const total = endDate - now;
            const days = Math.floor(total / (1000 * 60 * 60 * 24));
            const hours = Math.floor((total % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
            const minutes = Math.floor((total % (1000 * 60 * 60)) / (1000 * 60));
            const seconds = Math.floor((total % (1000 * 60)) / 1000);
            
            document.getElementById('days').textContent = days.toString().padStart(2, '0');
            document.getElementById('hours').textContent = hours.toString().padStart(2, '0');
            document.getElementById('minutes').textContent = minutes.toString().padStart(2, '0');
            document.getElementById('seconds').textContent = seconds.toString().padStart(2, '0');
        }
        
        updateCountdown();
        setInterval(updateCountdown, 1000);
        
        // Add to cart animation
        const addToCartButtons = document.querySelectorAll('.product-card button');
        addToCartButtons.forEach(button => {
            button.addEventListener('click', (e) => {
                e.preventDefault();
                button.innerHTML = '<i class="fas fa-check"></i>';
                button.classList.remove('bg-indigo-100', 'text-indigo-800');
                button.classList.add('bg-green-100', 'text-green-600');
                
                setTimeout(() => {
                    button.innerHTML = '<i class="fas fa-shopping-cart"></i>';
                    button.classList.remove('bg-green-100', 'text-green-600');
                    button.classList.add('bg-indigo-100', 'text-indigo-800');
                }, 1500);
            });
        });
    </script>
</body>
</html>
