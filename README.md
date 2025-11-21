<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Resource Rover Central Dashboard</title>
    <!-- Load Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Font Awesome for professional icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <style>
        /* Custom styles for professional, high-contrast design */
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;800&display=swap');
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f8fafc; /* Light background */
        }
        /* Color Palette: Navy (Primary) and Teal (Accent) */
        .bg-rover-navy { background-color: #1e293b; }
        .text-rover-teal { color: #14b8a6; }
        .bg-rover-teal { background-color: #14b8a6; }
        
        /* Input and Button Focus Styles */
        .form-focus:focus {
            border-color: #14b8aa;
            box-shadow: 0 0 0 3px rgba(20, 184, 166, 0.4);
        }

        /* Card styles for assets */
        .asset-card {
            transition: transform 0.2s, box-shadow 0.2s;
            cursor: pointer;
            border-left: 6px solid transparent;
        }
        .asset-card:hover {
            transform: translateY(-3px);
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.08);
        }
        .asset-in-use { border-left-color: #f97316; /* Orange */ }
        .asset-available { border-left-color: #10b981; /* Emerald Green */ }
        .asset-reserved { border-left-color: #3b82f6; /* Blue */ }
    </style>
</head>
<body class="flex min-h-screen">
    
    <!-- Sidebar / Authentication Panel -->
    <aside class="w-64 bg-rover-navy text-white p-6 shadow-xl hidden lg:block">
        <h2 class="text-3xl font-extrabold mb-8 text-rover-teal">
            <i class="fas fa-satellite-dish mr-2"></i> Rover
        </h2>

        <!-- User Status -->
        <div id="authStatus" class="mb-8 p-4 rounded-lg bg-gray-700/50">
            <div class="flex items-center space-x-3">
                <i class="fas fa-user-circle text-3xl text-gray-400"></i>
                <div>
                    <p class="font-semibold text-gray-200" id="currentUserName">Guest User</p>
                    <p class="text-xs text-gray-400" id="currentStatus">Unverified</p>
                </div>
            </div>
            <button onclick="simulateLogin()" class="mt-4 w-full py-2 text-sm font-bold rounded-lg bg-rover-teal hover:bg-teal-600 transition">
                <i class="fas fa-sign-in-alt mr-2"></i> Log In / Verify
            </button>
        </div>

        <!-- System Information -->
        <div class="space-y-4">
            <h3 class="text-lg font-semibold border-b border-gray-700 pb-2 mb-4">System Details</h3>
            
            <div class="flex items-center text-sm text-gray-300">
                <i class="fas fa-qrcode mr-3 w-5"></i>
                <span>Powered by QR Code Scan</span>
            </div>
            <div class="flex items-center text-sm text-gray-300">
                <i class="fas fa-user-shield mr-3 w-5"></i>
                <span>Admin Approval Required</span>
            </div>
            <div class="flex items-center text-sm text-gray-300">
                <i class="fas fa-database mr-3 w-5"></i>
                <span>Real-Time Inventory</span>
            </div>
        </div>

        <div class="mt-12 pt-6 border-t border-gray-700">
             <p class="text-xs text-gray-500 text-center">Inspired by Synergy Platform.</p>
        </div>
    </aside>

    <!-- Main Content Dashboard -->
    <main class="flex-grow p-4 sm:p-10">
        <header class="mb-8">
            <h1 class="text-3xl font-extrabold text-gray-900">
                Live Inventory Dashboard
            </h1>
            <p class="text-gray-600">Track mobile assets and room occupancy in real-time.</p>
        </header>

        <!-- Control Bar -->
        <div class="flex flex-col md:flex-row gap-4 mb-8 bg-white p-4 rounded-xl shadow-lg">
            <!-- Search Input -->
            <input type="text" id="searchInput" oninput="renderInventory()" placeholder="Search Asset Code, Name, or Holder..."
                   class="flex-grow p-3 border border-gray-300 rounded-lg form-focus transition">
            
            <!-- Status Filter -->
            <select id="statusFilter" onchange="renderInventory()" class="p-3 border border-gray-300 rounded-lg form-focus transition md:w-48">
                <option value="All">All Statuses</option>
                <option value="In Use">In Use (Borrowed/Occupied)</option>
                <option value="Available">Available (Ready)</option>
                <option value="Reserved">Reserved (Upcoming)</option>
            </select>
            
            <!-- Category Filter -->
            <select id="categoryFilter" onchange="renderInventory()" class="p-3 border border-gray-300 rounded-lg form-focus transition md:w-48">
                <option value="All">All Categories</option>
                <option value="HDMI">HDMI Cables</option>
                <option value="Remote">Remote Controls</option>
                <option value="Projector">Projectors</option>
                <option value="Laptop">Laptops</option>
                <option value="Tablet">Tablets</option>
                <option value="Mic">Microphones</option>
                <option value="Speaker">Speakers</option>
                <option value="Book">Books</option>
                <option value="Classroom">Classrooms</option>
                <option value="Private Room">Private Rooms</option>
            </select>
            
            <!-- Check Out Button (Direct Action) -->
            <button onclick="showCheckoutModal()" class="p-3 bg-rover-navy text-white rounded-lg font-semibold shadow-md hover:bg-gray-700 transition md:w-48">
                <i class="fas fa-qrcode mr-2"></i> Instant Check Out
            </button>
        </div>

        <!-- Inventory Grid -->
        <div id="inventoryContainer" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6">
            <!-- Asset cards will be injected here by JavaScript -->
        </div>

        <!-- No Results Message -->
        <p id="noResults" class="text-center text-xl text-gray-500 mt-12 hidden">
            <i class="fas fa-search-minus mr-2"></i> No resources match your current filter or search criteria.
        </p>
    </main>
    
    <!-- Modals -->
    
    <!-- 1. Authentication/Login Modal -->
    <div id="loginModal" class="fixed inset-0 bg-gray-900 bg-opacity-75 hidden flex items-center justify-center p-4 z-50">
        <div class="bg-white rounded-xl shadow-2xl p-6 w-full max-w-sm transform transition-all duration-300 scale-100">
            <h3 class="text-2xl font-bold mb-4 text-gray-900 text-rover-teal border-b pb-2">User Verification</h3>
            <p class="text-gray-700 mb-4">
                Enter your details to confirm your log-in with the faculty for verification. Admin approval is required for full access.
            </p>
            <div class="space-y-3">
                <input type="text" id="usernameInput" placeholder="Enter Username (e.g., Maria Santos)" class="w-full p-3 border border-gray-300 rounded-lg form-focus" value="Maria Santos">
                <input type="password" placeholder="Admin PIN (Required)" class="w-full p-3 border border-gray-300 rounded-lg form-focus" value="****">
            </div>
            <button onclick="confirmLogin()" class="mt-6 w-full py-3 bg-rover-navy text-white rounded-lg font-semibold hover:bg-gray-700 transition">
                Confirm Verification
            </button>
            <button onclick="closeModal('loginModal')" class="mt-2 w-full py-2 text-sm text-gray-600 hover:text-red-500">Cancel</button>
        </div>
    </div>
    
    <!-- 2. Check Out/QR Code Process Modal -->
    <div id="checkoutModal" class="fixed inset-0 bg-gray-900 bg-opacity-75 hidden flex items-center justify-center p-4 z-50">
        <div class="bg-white rounded-xl shadow-2xl p-8 w-full max-w-lg transform transition-all duration-300 scale-100">
            <h3 class="text-2xl font-bold mb-4 text-gray-900 text-rover-teal border-b pb-2">Resource Check-Out Workflow</h3>
            
            <ol class="space-y-4 text-gray-700 list-decimal list-inside">
                <li class="font-semibold">Locate the Resource <i class="fas fa-map-marker-alt text-orange-500 ml-2"></i></li>
                <p class="text-sm ml-6 font-normal">Find the physical item you wish to borrow (e.g., Projector P-01).</p>
                
                <li class="font-semibold">Scan the QR Code <i class="fas fa-qrcode text-rover-teal ml-2"></i></li>
                <p class="text-sm ml-6 font-normal">Use your phone to scan the unique QR code sticker affixed to the asset. This opens the digital check-out form.</p>
                
                <li class="font-semibold">Submit the Digital Form <i class="fas fa-file-alt text-blue-500 ml-2"></i></li>
                <p class="text-sm ml-6 font-normal">Fill in your name and destination. The asset is marked 'In Use'.</p>
                
                <li class="font-semibold">Admin Approval (If Required) <i class="fas fa-clipboard-check text-green-500 ml-2"></i></li>
                <p class="text-sm ml-6 font-normal">For high-value items, the system requires administrative approval before the item can be taken.</p>
            </ol>

            <button onclick="closeModal('checkoutModal')" class="mt-8 w-full py-3 bg-red-500 text-white rounded-lg font-semibold hover:bg-red-600 transition">
                Close & Return to Dashboard
            </button>
        </div>
    </div>
    
    <!-- 3. Reservation Modal (NEW FEATURE) -->
    <div id="reservationModal" class="fixed inset-0 bg-gray-900 bg-opacity-75 hidden flex items-center justify-center p-4 z-50">
        <div class="bg-white rounded-xl shadow-2xl p-8 w-full max-w-lg transform transition-all duration-300 scale-100">
            <h3 class="text-2xl font-bold mb-6 text-gray-900 text-blue-600 border-b pb-2">Reserve Resource: <span id="reserveAssetName" class="font-extrabold text-rover-navy"></span></h3>
            
            <div class="space-y-4">
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div>
                        <label for="reserveDate" class="block text-sm font-medium text-gray-700">Reservation Date</label>
                        <input type="date" id="reserveDate" class="w-full p-3 border border-gray-300 rounded-lg form-focus mt-1" required>
                    </div>
                    <div>
                        <label for="reserveTime" class="block text-sm font-medium text-gray-700">Start Time</label>
                        <input type="time" id="reserveTime" class="w-full p-3 border border-gray-300 rounded-lg form-focus mt-1" required>
                    </div>
                </div>
                
                <div>
                    <label for="reserveDuration" class="block text-sm font-medium text-gray-700">Approx. Duration (Hours)</label>
                    <input type="number" id="reserveDuration" min="1" max="8" value="2" class="w-full p-3 border border-gray-300 rounded-lg form-focus mt-1" required>
                </div>
                
                <div>
                    <label for="reservePurpose" class="block text-sm font-medium text-gray-700">Purpose / Destination</label>
                    <input type="text" id="reservePurpose" placeholder="e.g., Room 203 for Thesis Defense" class="w-full p-3 border border-gray-300 rounded-lg form-focus mt-1" required>
                </div>
            </div>

            <input type="hidden" id="assetIdToReserve">

            <button onclick="confirmReservation()" class="mt-8 w-full py-3 bg-blue-600 text-white rounded-lg font-semibold hover:bg-blue-700 transition">
                <i class="fas fa-calendar-check mr-2"></i> Confirm Reservation
            </button>
            <button onclick="closeModal('reservationModal')" class="mt-2 w-full py-2 text-sm text-gray-600 hover:text-red-500">Cancel</button>
        </div>
    </div>

    <script>
        // --- DATA SETUP ---
        const TEACHERS = ["Maria Santos", "Ricardo Dela Cruz", "Elena Fernandez", "Jose Reyes", "Sophia Lim"];
        const STUDENTS = ["Paulo Mendoza", "Anna Garcia", "Luis Torres", "Bea Cruz", "Nico Diaz"];
        const ALL_USERS = ["Available", ...TEACHERS, ...STUDENTS]; // Added 'Available' to the user list

        // Function to get a random initial assignment
        function getRandomAssignment(index) {
            // Assign some items as reserved initially
            if (index % 5 === 0) {
                const futureDate = new Date();
                futureDate.setDate(futureDate.getDate() + Math.floor(Math.random() * 5) + 1); // 1 to 5 days from now
                const userIndex = Math.floor(Math.random() * TEACHERS.length);
                const reservationTime = '10:00 AM';
                return { 
                    holder: TEACHERS[userIndex], 
                    location: "Reserved - Upcoming", 
                    status: "Reserved", 
                    timestamp: `${futureDate.toDateString().slice(4, 10)} @ ${reservationTime}` 
                };
            }
            
            // Assign some items as available
            if (index % 3 === 0) {
                return { holder: "Available", location: "Storage", status: "Available", timestamp: "" };
            }
            
            // Assign the rest as in use
            const userIndex = Math.floor(Math.random() * ALL_USERS.length);
            const holder = ALL_USERS[userIndex];
            
            const locations = ["Room 101", "Faculty Desk", "Conference C", "Library 3F", "Student Hub"];
            const location = locations[Math.floor(Math.random() * locations.length)];
            
            const status = "In Use";
            
            const hours = 8 + Math.floor(Math.random() * 8); // 8 AM to 4 PM
            const minutes = Math.floor(Math.random() * 60);
            const timeString = `${String(hours).padStart(2, '0')}:${String(minutes).padStart(2, '0')}`;

            return { holder, location, status, timestamp: timeString };
        }
        
        // Comprehensive Inventory Data (20 Items)
        const BASE_INVENTORY_ITEMS = [
            { code: "HDMI", name: "HDMI Cable", category: "HDMI", count: 5 },
            { code: "REM", name: "Remote Control", category: "Remote", count: 3 },
            { code: "PRO", name: "Projector (Portable)", category: "Projector", count: 3 },
            { code: "LAP", name: "Laptop (Spare)", category: "Laptop", count: 3 },
            { code: "TAB", name: "Tablet (Media)", category: "Tablet", count: 2 },
            { code: "MIC", name: "Portable Microphone", category: "Mic", count: 2 },
            { code: "SPK", name: "Portable Speaker", category: "Speaker", count: 1 },
            { code: "BOOK", name: "Research Methods Book", category: "Book", count: 1 },
            { code: "CROOM", name: "Classroom", category: "Classroom", count: 2 },
            { code: "PROOM", name: "Private Room", category: "Private Room", count: 1 }
        ];

        let INVENTORY_DATA = [];
        let index = 0;
        
        BASE_INVENTORY_ITEMS.forEach(item => {
            for (let i = 1; i <= item.count; i++) {
                const itemCode = `${item.code} #0${i}`;
                const assignment = getRandomAssignment(index++);
                
                INVENTORY_DATA.push({
                    id: index,
                    assetCode: itemCode,
                    assetName: `${item.name}`,
                    category: item.category,
                    holder: assignment.holder,
                    location: assignment.location,
                    status: assignment.status,
                    timestamp: assignment.timestamp
                });
            }
        });

        // --- CORE UI LOGIC ---

        const container = document.getElementById('inventoryContainer');
        const searchInput = document.getElementById('searchInput');
        const statusFilter = document.getElementById('statusFilter');
        const categoryFilter = document.getElementById('categoryFilter');
        const noResults = document.getElementById('noResults');

        let isUserLoggedIn = false;
        let currentUserId = "Maria Santos"; // Default username for reservation

        // --- MODAL & AUTH FUNCTIONS ---
        
        function simulateLogin() {
            if (isUserLoggedIn) {
                alert(`You are already logged in as ${currentUserId}.`);
                return;
            }
            document.getElementById('loginModal').classList.remove('hidden');
        }

        function confirmLogin() {
            const username = document.getElementById('usernameInput').value;
            if (username.trim() === "") {
                alert("Please enter a username.");
                return;
            }

            // Simulate successful login and admin verification
            isUserLoggedIn = true;
            currentUserId = username;
            document.getElementById('currentUserName').textContent = username;
            document.getElementById('currentStatus').textContent = "Verified, Admin Approved";
            document.getElementById('authStatus').classList.add('bg-green-700/50');
            document.getElementById('authStatus').classList.remove('bg-gray-700/50');
            closeModal('loginModal');
            alert(`Welcome, ${username}! Your login is confirmed. You can now Reserve and Check Out resources (subject to Admin approval).`);
        }

        function showCheckoutModal() {
            document.getElementById('checkoutModal').classList.remove('hidden');
        }

        function closeModal(modalId) {
            document.getElementById(modalId).classList.add('hidden');
        }
        
        // --- RESERVATION FUNCTIONS ---

        function showReservationModal(assetId) {
            if (!isUserLoggedIn) {
                alert("You must log in and be verified by the faculty/admin before making a reservation.");
                simulateLogin();
                return;
            }
            
            const asset = INVENTORY_DATA.find(a => a.id === assetId);
            
            if (!asset || asset.status !== 'Available') {
                 alert("This item is not available for immediate reservation.");
                 return;
            }

            document.getElementById('reserveAssetName').textContent = `${asset.assetName} (${asset.assetCode})`;
            document.getElementById('assetIdToReserve').value = assetId;

            // Pre-fill date to tomorrow
            const tomorrow = new Date();
            tomorrow.setDate(tomorrow.getDate() + 1);
            const dateString = tomorrow.toISOString().substring(0, 10);
            document.getElementById('reserveDate').value = dateString;

            document.getElementById('reservationModal').classList.remove('hidden');
        }

        function confirmReservation() {
            const assetId = parseInt(document.getElementById('assetIdToReserve').value);
            const asset = INVENTORY_DATA.find(a => a.id === assetId);

            const date = document.getElementById('reserveDate').value;
            const time = document.getElementById('reserveTime').value;
            const duration = document.getElementById('reserveDuration').value;
            const purpose = document.getElementById('reservePurpose').value;

            if (!date || !time || !duration || !purpose) {
                alert("Please fill in all reservation fields.");
                return;
            }
            
            // --- Simulated Database Update ---
            asset.holder = currentUserId;
            asset.status = "Reserved";
            asset.location = `Reservation for: ${purpose}`;
            asset.timestamp = `${date} @ ${time} (${duration} hrs)`;
            
            closeModal('reservationModal');
            renderInventory(); // Re-render the cards to show the new status
            
            alert(`SUCCESS! ${asset.assetCode} has been RESERVED by ${currentUserId} for ${date} at ${time}. Admin approval notification sent.`);
        }


        // --- RENDERING & FILTERING ---
        
        function getAssetIcon(category) {
            switch(category) {
                case 'HDMI': return 'fa-video';
                case 'Remote': return 'fa-gamepad';
                case 'Projector': return 'fa-projector';
                case 'Laptop': return 'fa-laptop';
                case 'Tablet': return 'fa-tablet-alt';
                case 'Mic': return 'fa-microphone-alt';
                case 'Speaker': return 'fa-volume-up';
                case 'Book': return 'fa-book-open';
                case 'Classroom': return 'fa-chalkboard-teacher';
                case 'Private Room': return 'fa-door-closed';
                default: return 'fa-cube';
            }
        }

        /**
         * Renders a single asset card.
         */
        function renderCard(asset) {
            const isAvailable = asset.status === 'Available';
            const isReserved = asset.status === 'Reserved';
            
            let statusClass = 'asset-available';
            let statusIcon = 'fa-check';
            let iconColor = 'text-green-600';

            if (!isAvailable) {
                statusClass = isReserved ? 'asset-reserved' : 'asset-in-use';
                statusIcon = isReserved ? 'fa-calendar-alt' : 'fa-hand-holding';
                iconColor = isReserved ? 'text-blue-600' : 'text-orange-500';
            }

            const holderText = isAvailable ? 'Ready to Borrow' : asset.holder;
            const locationText = isAvailable ? asset.location : asset.location;
            const timestampText = isAvailable ? 'N/A' : asset.timestamp;

            const card = document.createElement('div');
            card.className = `asset-card p-6 rounded-xl shadow-md bg-white ${statusClass}`;
            card.onclick = () => showDetails(asset);
            card.innerHTML = `
                <div class="flex items-start justify-between">
                    <div>
                        <span class="text-xs font-semibold uppercase text-gray-500">${asset.category}</span>
                        <h3 class="text-xl font-bold text-gray-900">${asset.assetCode}</h3>
                    </div>
                    <i class="fas ${statusIcon} text-2xl ${iconColor}"></i>
                </div>
                
                <p class="text-sm font-semibold mt-1 mb-3 text-gray-700">${asset.assetName}</p>
                
                <div class="mt-4 text-sm space-y-2">
                    <p class="flex items-center">
                        <i class="fas fa-user-tag w-5 mr-2 text-gray-500"></i>
                        <span class="font-semibold text-gray-700">Holder:</span> <span class="truncate">${holderText}</span>
                    </p>
                    <p class="flex items-center">
                        <i class="fas fa-map-marked-alt w-5 mr-2 text-gray-500"></i>
                        <span class="font-semibold text-gray-700">Location:</span> <span class="truncate">${locationText}</span>
                    </p>
                    <p class="flex items-center">
                        <i class="fas fa-clock w-5 mr-2 text-gray-500"></i>
                        <span class="font-semibold text-gray-700">${isReserved ? 'Reserved Time:' : 'Borrowed Time:'}</span> <span class="truncate">${timestampText}</span>
                    </p>
                    ${isAvailable ? `
                        <button onclick="event.stopPropagation(); showReservationModal(${asset.id})" class="mt-3 w-full py-2 text-sm font-bold rounded-lg bg-blue-500 text-white hover:bg-blue-600 transition">
                            <i class="fas fa-calendar-plus mr-2"></i> Reserve Now
                        </button>` : ''}
                </div>
            `;
            return card;
        }

        /**
         * Filters and renders the inventory list based on UI inputs.
         */
        function renderInventory() {
            container.innerHTML = '';
            const searchTerm = searchInput.value.toLowerCase();
            const filterStatus = statusFilter.value;
            const filterCategory = categoryFilter.value;

            const filteredInventory = INVENTORY_DATA.filter(asset => {
                const matchesSearch = asset.assetCode.toLowerCase().includes(searchTerm) || 
                                      asset.assetName.toLowerCase().includes(searchTerm) ||
                                      asset.holder.toLowerCase().includes(searchTerm) ||
                                      asset.location.toLowerCase().includes(searchTerm);
                
                const matchesStatus = filterStatus === 'All' || asset.status === filterStatus;
                const matchesCategory = filterCategory === 'All' || asset.category === filterCategory;

                return matchesSearch && matchesStatus && matchesCategory;
            });

            if (filteredInventory.length === 0) {
                noResults.classList.remove('hidden');
            } else {
                noResults.classList.add('hidden');
                filteredInventory.forEach(asset => {
                    container.appendChild(renderCard(asset));
                });
            }
        }

        /**
         * Shows a modal with detailed asset information.
         */
        function showDetails(asset) {
            let actionText = '';
            if (asset.status === 'Available') {
                actionText = 'Reserve this item now or proceed to the Faculty for QR check-out.';
            } else if (asset.status === 'Reserved') {
                actionText = 'This item is reserved. Please contact the holder if you need it urgently.';
            } else {
                actionText = 'This item is currently checked out. Expected return time is unknown.';
            }

            alert(`--- Asset Details: ${asset.assetCode} ---\n\n` +
                  `Name: ${asset.assetName}\n` +
                  `Category: ${asset.category}\n` +
                  `Current Status: ${asset.status}\n` +
                  `\n--- Status Information ---\n` +
                  `Current Holder: ${asset.holder}\n` +
                  `Location/Purpose: ${asset.location}\n` +
                  `Time Logged: ${asset.timestamp}\n\n` +
                  `Action Guide: ${actionText}`);
        }

        // Initial Load
        window.onload = renderInventory;
    </script>
</body>
</html>
