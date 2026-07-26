<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Complete School Management System - The Educators</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/html2pdf.js/0.10.1/html2pdf.bundle.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf-autotable/3.5.31/jspdf.plugin.autotable.min.js"></script>
    
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { background: #f0f2f5; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; }
        
        .bg-gradient-primary { 
            background: linear-gradient(135deg, #1e3a8a 0%, #3b82f6 50%, #1e3a8a 100%); 
        }
        .bg-gradient-header { 
            background: linear-gradient(135deg, #1e3a8a 0%, #2563eb 100%); 
        }
        
        @keyframes slideIn {
            from { transform: translateY(-20px); opacity: 0; }
            to { transform: translateY(0); opacity: 1; }
        }
        @keyframes pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.05); }
        }
        .animate-slide-in { animation: slideIn 0.5s ease-out; }
        .animate-pulse { animation: pulse 2s infinite; }
        
        .stats-card {
            transition: all 0.3s ease;
            cursor: pointer;
            position: relative;
            overflow: hidden;
        }
        .stats-card:hover {
            transform: translateY(-8px);
            box-shadow: 0 20px 25px -5px rgba(0,0,0,0.1), 0 10px 10px -5px rgba(0,0,0,0.04);
        }
        .stats-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 4px;
            background: linear-gradient(90deg, #3b82f6, #8b5cf6, #ec4899);
        }
        
        ::-webkit-scrollbar { width: 8px; height: 8px; }
        ::-webkit-scrollbar-track { background: #f1f1f1; border-radius: 10px; }
        ::-webkit-scrollbar-thumb { background: linear-gradient(135deg, #3b82f6, #8b5cf6); border-radius: 10px; }
        
        @media print {
            .no-print { display: none !important; }
            .print-only { display: block !important; }
            body { background: white; }
            .modal-content { box-shadow: none !important; border: 1px solid #ddd !important; }
            .page-break { page-break-before: always; }
        }
        
        .tab-btn {
            transition: all 0.3s ease;
            position: relative;
        }
        .tab-btn.active {
            background: #1e3a8a;
            color: white;
        }
        .tab-btn.active::after {
            content: '';
            position: absolute;
            bottom: -2px;
            left: 50%;
            transform: translateX(-50%);
            width: 60%;
            height: 3px;
            background: #3b82f6;
            border-radius: 2px;
        }
        
        .toast {
            position: fixed;
            top: 20px;
            right: 20px;
            z-index: 9999;
            padding: 16px 24px;
            border-radius: 12px;
            color: white;
            font-weight: bold;
            box-shadow: 0 10px 40px rgba(0,0,0,0.2);
            transform: translateX(120%);
            transition: transform 0.5s cubic-bezier(0.68, -0.55, 0.265, 1.55);
            max-width: 400px;
        }
        .toast.show { transform: translateX(0); }
        .toast.success { background: linear-gradient(135deg, #10b981, #059669); }
        .toast.error { background: linear-gradient(135deg, #ef4444, #dc2626); }
        .toast.warning { background: linear-gradient(135deg, #f59e0b, #d97706); }
        .toast.info { background: linear-gradient(135deg, #3b82f6, #1e3a8a); }
        
        .badge-pulse { animation: pulse 1.5s infinite; }
        .table-row-hover:hover { background: #f0f7ff; cursor: pointer; }
        
        .subject-tag {
            display: inline-block;
            padding: 2px 10px;
            border-radius: 12px;
            font-size: 10px;
            font-weight: bold;
            margin: 2px;
        }
        .subject-tag:hover {
            transform: scale(1.05);
            box-shadow: 0 2px 8px rgba(0,0,0,0.1);
        }
        
        .deleted-item {
            background: #fee2e2;
            border-left: 4px solid #ef4444;
        }
        
        .restore-btn {
            background: #10b981;
            color: white;
            padding: 2px 10px;
            border-radius: 4px;
            font-size: 11px;
            cursor: pointer;
            transition: all 0.3s;
        }
        .restore-btn:hover {
            background: #059669;
        }
        
        .subject-card {
            transition: all 0.3s ease;
            border-radius: 12px;
            border: 1px solid #e5e7eb;
        }
        .subject-card:hover {
            box-shadow: 0 8px 25px rgba(0,0,0,0.1);
            transform: translateY(-2px);
        }
        
        /* Print Report Styles */
        .report-card {
            background: white;
            padding: 30px;
            border-radius: 12px;
            box-shadow: 0 4px 20px rgba(0,0,0,0.1);
        }
        .report-header {
            text-align: center;
            border-bottom: 3px double #1e3a8a;
            padding-bottom: 15px;
            margin-bottom: 20px;
        }
        .report-header h1 {
            font-size: 24px;
            font-weight: 900;
            color: #1e3a8a;
        }
        .report-header h2 {
            font-size: 14px;
            color: #4b5563;
        }
        .report-student-info {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 10px;
            margin-bottom: 20px;
            padding: 15px;
            background: #f8fafc;
            border-radius: 8px;
        }
        .report-student-info .label {
            font-weight: bold;
            color: #4b5563;
            font-size: 12px;
        }
        .report-student-info .value {
            font-weight: bold;
            color: #1e3a8a;
        }
        .report-marks-table {
            width: 100%;
            border-collapse: collapse;
            margin-bottom: 20px;
        }
        .report-marks-table th {
            background: #1e3a8a;
            color: white;
            padding: 8px 12px;
            text-align: center;
            font-size: 12px;
        }
        .report-marks-table td {
            padding: 8px 12px;
            border: 1px solid #e5e7eb;
            text-align: center;
            font-size: 13px;
        }
        .report-marks-table .total-row {
            background: #dbeafe;
            font-weight: bold;
        }
        .report-signatures {
            display: flex;
            justify-content: space-between;
            margin-top: 40px;
            padding-top: 20px;
            border-top: 2px dashed #d1d5db;
        }
        .report-signatures .sig {
            text-align: center;
            width: 200px;
        }
        .report-signatures .sig-line {
            border-top: 2px solid #1e3a8a;
            padding-top: 8px;
            margin-top: 30px;
            font-size: 12px;
            font-weight: bold;
        }
        
        /* Role based access */
        .admin-only { display: none; }
        .teacher-only { display: none; }
        .principal-only { display: none; }
        
        body.user-role-admin .admin-only { display: block; }
        body.user-role-admin .admin-only-inline { display: inline-block; }
        body.user-role-teacher .teacher-only { display: block; }
        body.user-role-teacher .teacher-only-inline { display: inline-block; }
        body.user-role-principal .principal-only { display: block; }
        body.user-role-principal .principal-only-inline { display: inline-block; }
        
        .user-role-admin .admin-only { display: block; }
        .user-role-teacher .teacher-only { display: block; }
        .user-role-principal .principal-only { display: block; }
    </style>
</head>
<body>

    <!-- ==================== TOAST ==================== -->
    <div id="toast" class="toast"></div>

    <!-- ==================== LOGIN ==================== -->
    <div id="loginScreen" class="min-h-screen flex items-center justify-center p-4 bg-gradient-primary">
        <div class="bg-white w-full max-w-md rounded-3xl shadow-2xl p-8 relative overflow-hidden">
            <div class="absolute top-0 right-0 w-32 h-32 bg-blue-100 rounded-full opacity-20 -mr-10 -mt-10"></div>
            <div class="absolute bottom-0 left-0 w-40 h-40 bg-indigo-100 rounded-full opacity-20 -ml-16 -mb-16"></div>
            
            <div class="flex justify-center mb-6 relative">
                <div class="w-28 h-28 bg-gradient-to-br from-blue-600 to-blue-800 rounded-3xl shadow-xl flex items-center justify-center">
                    <i class="fa-solid fa-graduation-cap text-white text-5xl"></i>
                </div>
            </div>

            <div class="text-center mb-8">
                <h1 class="text-4xl font-extrabold text-gray-900">The Educators</h1>
                <p class="text-blue-600 font-bold text-sm mt-1">Ahmed Haseeb Campus, Mor Kunda</p>
                <p class="text-gray-500 text-xs mt-2">Complete School Management System v11.0</p>
            </div>

            <form onsubmit="event.preventDefault(); handleLogin();" class="space-y-5">
                <div>
                    <label class="block text-gray-700 text-xs font-bold mb-2 uppercase tracking-wider">
                        <i class="fa-regular fa-user mr-1"></i> Username
                    </label>
                    <div class="relative group">
                        <div class="absolute inset-y-0 left-0 pl-3 flex items-center pointer-events-none">
                            <i class="fa-regular fa-user text-gray-400 group-focus-within:text-blue-600 transition"></i>
                        </div>
                        <input type="text" id="loginUsername" value="admin" 
                               class="w-full pl-10 pr-3 py-3.5 border-2 border-gray-200 rounded-xl focus:border-blue-500 focus:outline-none transition">
                    </div>
                </div>

                <div>
                    <label class="block text-gray-700 text-xs font-bold mb-2 uppercase tracking-wider">
                        <i class="fa-solid fa-lock mr-1"></i> Password
                    </label>
                    <div class="relative group">
                        <div class="absolute inset-y-0 left-0 pl-3 flex items-center pointer-events-none">
                            <i class="fa-solid fa-lock text-gray-400 group-focus-within:text-blue-600 transition"></i>
                        </div>
                        <input type="password" id="loginPassword" value="admin123"
                               class="w-full pl-10 pr-3 py-3.5 border-2 border-gray-200 rounded-xl focus:border-blue-500 focus:outline-none transition">
                        <button type="button" onclick="togglePasswordVisibility()" class="absolute inset-y-0 right-0 pr-3 flex items-center">
                            <i class="fa-regular fa-eye text-gray-400 hover:text-gray-600 transition" id="togglePasswordIcon"></i>
                        </button>
                    </div>
                </div>

                <div>
                    <label class="block text-gray-700 text-xs font-bold mb-2 uppercase tracking-wider">
                        <i class="fa-regular fa-user mr-1"></i> Select Role
                    </label>
                    <select id="loginRole" class="w-full border-2 border-gray-200 rounded-xl px-4 py-3.5 focus:border-blue-500 focus:outline-none">
                        <option value="admin">Admin</option>
                        <option value="teacher">Teacher</option>
                        <option value="principal">Principal</option>
                    </select>
                </div>

                <button type="submit" class="w-full bg-gradient-to-r from-blue-600 to-blue-700 hover:from-blue-700 hover:to-blue-800 text-white font-bold py-3.5 rounded-xl transition flex items-center justify-center gap-2 shadow-lg hover:shadow-xl transform hover:scale-[1.02]">
                    <i class="fa-solid fa-right-to-bracket"></i> Sign In
                </button>
            </form>

            <div class="mt-6 pt-4 border-t border-gray-200">
                <p class="text-gray-500 text-xs text-center mb-2">📋 Demo Accounts</p>
                <div class="grid grid-cols-3 gap-1 text-[10px] text-gray-600">
                    <div class="bg-gray-50 rounded p-1 text-center"><span class="font-bold text-blue-600">admin</span><br>admin123</div>
                    <div class="bg-gray-50 rounded p-1 text-center"><span class="font-bold text-green-600">teacher</span><br>teacher123</div>
                    <div class="bg-gray-50 rounded p-1 text-center"><span class="font-bold text-purple-600">principal</span><br>principal123</div>
                </div>
                <p class="text-gray-400 text-xs text-center mt-2">Select role before login</p>
            </div>

            <div class="text-center mt-4">
                <p class="text-gray-400 text-xs">Developed by <span class="text-blue-600 font-bold">Muhammad Saleem</span></p>
            </div>
        </div>
    </div>

    <!-- ==================== MAIN DASHBOARD ==================== -->
    <div id="mainDashboard" class="hidden">
        
        <!-- Header -->
        <nav class="bg-gradient-header text-white shadow-lg sticky top-0 z-40 no-print">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="flex items-center justify-between h-16">
                    <div class="flex items-center gap-3">
                        <div class="w-10 h-10 bg-white rounded-xl flex items-center justify-center shadow-md">
                            <i class="fa-solid fa-graduation-cap text-blue-600 text-xl"></i>
                        </div>
                        <div>
                            <h1 class="font-bold text-lg">The Educators</h1>
                            <p class="text-xs text-blue-200 hidden sm:block">Ahmed Haseeb Campus, Mor Kunda</p>
                        </div>
                    </div>
                    
                    <div class="flex items-center gap-3 md:gap-4">
                        <span class="text-xs hidden md:inline">
                            <i class="fa-regular fa-calendar mr-1"></i>
                            <span id="currentDate"></span>
                        </span>
                        <span class="text-xs bg-white/20 px-3 py-1 rounded-full">
                            <i class="fa-regular fa-user mr-1"></i>
                            <span id="currentUserRoleDisplay">Admin</span>
                        </span>
                        <div class="relative group">
                            <button class="flex items-center gap-2 bg-white/10 hover:bg-white/20 px-3 py-1.5 rounded-lg transition text-sm">
                                <i class="fa-regular fa-user"></i>
                                <span id="currentUserRole">Admin</span>
                                <i class="fa-solid fa-chevron-down text-xs"></i>
                            </button>
                            <div class="absolute right-0 mt-2 w-48 bg-white rounded-xl shadow-xl hidden group-hover:block overflow-hidden">
                                <div class="p-3 border-b border-gray-100">
                                    <p class="text-sm font-bold text-gray-800" id="currentUserName">Admin</p>
                                    <p class="text-xs text-gray-500" id="currentUserRoleText">Administrator</p>
                                </div>
                                <button onclick="handleLogout()" class="w-full text-left px-4 py-2 text-sm text-red-600 hover:bg-red-50 transition flex items-center gap-2">
                                    <i class="fa-solid fa-right-from-bracket"></i> Logout
                                </button>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </nav>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-6">
            
            <!-- Stats -->
            <div class="grid grid-cols-2 md:grid-cols-4 lg:grid-cols-6 gap-4 mb-6 no-print">
                <div class="stats-card bg-white rounded-2xl shadow-sm p-4 text-center">
                    <div class="text-blue-600 text-2xl mb-1"><i class="fa-solid fa-users"></i></div>
                    <p class="text-2xl font-bold text-gray-800" id="totalStudents">0</p>
                    <p class="text-xs text-gray-500 font-bold uppercase">Students</p>
                </div>
                
                <div class="stats-card bg-white rounded-2xl shadow-sm p-4 text-center">
                    <div class="text-green-600 text-2xl mb-1"><i class="fa-solid fa-chalkboard-user"></i></div>
                    <p class="text-2xl font-bold text-gray-800" id="totalTeachers">0</p>
                    <p class="text-xs text-gray-500 font-bold uppercase">Teachers</p>
                </div>
                
                <div class="stats-card bg-white rounded-2xl shadow-sm p-4 text-center">
                    <div class="text-purple-600 text-2xl mb-1"><i class="fa-solid fa-school"></i></div>
                    <p class="text-2xl font-bold text-gray-800">10</p>
                    <p class="text-xs text-gray-500 font-bold uppercase">Classes</p>
                </div>
                
                <div class="stats-card bg-white rounded-2xl shadow-sm p-4 text-center">
                    <div class="text-orange-600 text-2xl mb-1"><i class="fa-solid fa-clipboard-check"></i></div>
                    <p class="text-2xl font-bold text-gray-800" id="totalAttendance">0%</p>
                    <p class="text-xs text-gray-500 font-bold uppercase">Attendance</p>
                </div>
                
                <div class="stats-card bg-white rounded-2xl shadow-sm p-4 text-center">
                    <div class="text-red-600 text-2xl mb-1"><i class="fa-solid fa-book"></i></div>
                    <p class="text-2xl font-bold text-gray-800" id="totalSubjects">0</p>
                    <p class="text-xs text-gray-500 font-bold uppercase">Subjects</p>
                </div>
                
                <div class="stats-card bg-white rounded-2xl shadow-sm p-4 text-center">
                    <div class="text-pink-600 text-2xl mb-1"><i class="fa-solid fa-coins"></i></div>
                    <p class="text-2xl font-bold text-gray-800" id="totalFees">₨0</p>
                    <p class="text-xs text-gray-500 font-bold uppercase">Tuition Fees</p>
                </div>
            </div>

            <!-- Tabs -->
            <div class="bg-white rounded-2xl shadow-sm border border-gray-100 overflow-hidden mb-6 no-print">
                <div class="flex flex-wrap border-b border-gray-200 overflow-x-auto">
                    <button class="tab-btn active px-5 py-3 text-sm font-bold text-gray-700 hover:bg-gray-50 transition whitespace-nowrap" data-tab="students">
                        <i class="fa-regular fa-user mr-2"></i> Students
                    </button>
                    <button class="tab-btn px-5 py-3 text-sm font-bold text-gray-700 hover:bg-gray-50 transition whitespace-nowrap" data-tab="t
