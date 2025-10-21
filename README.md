<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sistema de Avaliação Neurológica - Hanseníase</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf-autotable/3.5.25/jspdf.plugin.autotable.min.js"></script>
    <style>
        :root {
            --primary: #2c6e49;
            --primary-light: #4c956c;
            --primary-dark: #1b4d2e;
            --secondary: #d68c45;
            --secondary-light: #e9b384;
            --accent: #4a7c59;
            --light: #fefee3;
            --light-gray: #f8f9fa;
            --dark: #1d3557;
            --danger: #e63946;
            --success: #40916c;
            --warning: #ff9f1c;
            --info: #457b9d;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background: linear-gradient(135deg, #f5f7fa 0%, #e4edf5 100%);
            color: #333;
            min-height: 100vh;
        }
        
        .container {
            max-width: 1400px;
            margin: 0 auto;
            padding: 20px;
        }
        
        header {
            background: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%);
            color: white;
            padding: 15px 0;
            box-shadow: 0 4px 12px rgba(0,0,0,0.1);
            position: sticky;
            top: 0;
            z-index: 100;
        }
        
        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .logo {
            display: flex;
            align-items: center;
        }
        
        .logo i {
            font-size: 2rem;
            margin-right: 10px;
        }
        
        .logo h1 {
            font-size: 1.5rem;
            font-weight: 600;
        }
        
        .nav-menu {
            display: flex;
            list-style: none;
        }
        
        .nav-menu li {
            margin-left: 20px;
        }
        
        .nav-menu a {
            color: white;
            text-decoration: none;
            padding: 8px 15px;
            border-radius: 4px;
            transition: all 0.3s;
            display: flex;
            align-items: center;
        }
        
        .nav-menu a i {
            margin-right: 5px;
        }
        
        .nav-menu a:hover {
            background-color: rgba(255, 255, 255, 0.15);
            transform: translateY(-2px);
        }
        
        .user-info {
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .user-avatar {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            background-color: var(--secondary);
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-weight: bold;
        }
        
        .main-content {
            display: grid;
            grid-template-columns: 280px 1fr;
            gap: 25px;
            margin-top: 25px;
        }
        
        .sidebar {
            background: white;
            border-radius: 12px;
            padding: 25px 20px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.08);
            height: fit-content;
            position: sticky;
            top: 100px;
        }
        
        .sidebar-menu {
            list-style: none;
        }
        
        .sidebar-menu li {
            margin-bottom: 8px;
        }
        
        .sidebar-menu a {
            display: flex;
            align-items: center;
            padding: 12px 15px;
            color: var(--dark);
            text-decoration: none;
            border-radius: 8px;
            transition: all 0.3s;
        }
        
        .sidebar-menu a i {
            margin-right: 12px;
            font-size: 1.2rem;
            width: 24px;
            text-align: center;
        }
        
        .sidebar-menu a:hover, .sidebar-menu a.active {
            background: linear-gradient(135deg, var(--primary) 0%, var(--primary-light) 100%);
            color: white;
            font-weight: 500;
            transform: translateX(5px);
        }
        
        .content {
            background-color: white;
            border-radius: 12px;
            padding: 25px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.08);
            min-height: 600px;
        }
        
        .section {
            display: none;
            animation: fadeIn 0.5s ease;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        .section.active {
            display: block;
        }
        
        .section-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 25px;
            padding-bottom: 15px;
            border-bottom: 2px solid var(--light);
        }
        
        .section-header h2 {
            color: var(--primary);
            font-size: 1.8rem;
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .section-header h2 i {
            color: var(--secondary);
        }
        
        .form-section {
            margin-bottom: 30px;
            padding: 20px;
            border-radius: 10px;
            background-color: var(--light-gray);
            box-shadow: 0 2px 8px rgba(0,0,0,0.05);
            transition: all 0.3s;
        }
        
        .form-section:hover {
            box-shadow: 0 4px 12px rgba(0,0,0,0.08);
        }
        
        .form-section h3 {
            color: var(--primary);
            margin-bottom: 18px;
            padding-bottom: 8px;
            border-bottom: 2px solid var(--secondary-light);
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .form-section h3 i {
            color: var(--secondary);
        }
        
        .form-group {
            margin-bottom: 18px;
        }
        
        .form-group label {
            display: block;
            margin-bottom: 8px;
            font-weight: 500;
            color: var(--dark);
        }
        
        .form-group input, .form-group select, .form-group textarea {
            width: 100%;
            padding: 12px 15px;
            border: 1px solid #ddd;
            border-radius: 8px;
            font-size: 1rem;
            transition: all 0.3s;
        }
        
        .form-group input:focus, .form-group select:focus, .form-group textarea:focus {
            border-color: var(--primary);
            box-shadow: 0 0 0 3px rgba(44, 110, 73, 0.1);
            outline: none;
        }
        
        .form-row {
            display: flex;
            gap: 20px;
            margin-bottom: 18px;
        }
        
        .form-row .form-group {
            flex: 1;
        }
        
        .evaluation-table {
            width: 100%;
            border-collapse: collapse;
            margin-bottom: 25px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.05);
            border-radius: 8px;
            overflow: hidden;
        }
        
        .evaluation-table th, .evaluation-table td {
            border: 1px solid #e0e0e0;
            padding: 12px;
            text-align: center;
        }
        
        .evaluation-table th {
            background: linear-gradient(135deg, var(--primary) 0%, var(--primary-light) 100%);
            color: white;
            font-weight: 500;
        }
        
        .evaluation-table tr:nth-child(even) {
            background-color: #f9f9f9;
        }
        
        .evaluation-table tr:hover {
            background-color: #f0f7f4;
        }
        
        .small-input {
            width: 80px;
            padding: 8px;
            text-align: center;
        }
        
        .btn {
            padding: 12px 20px;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-weight: 500;
            transition: all 0.3s;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
        }
        
        .btn i {
            font-size: 1.1rem;
        }
        
        .btn-primary {
            background: linear-gradient(135deg, var(--primary) 0%, var(--primary-light) 100%);
            color: white;
        }
        
        .btn-secondary {
            background: linear-gradient(135deg, #6c757d 0%, #868e96 100%);
            color: white;
        }
        
        .btn-accent {
            background: linear-gradient(135deg, var(--secondary) 0%, var(--secondary-light) 100%);
            color: white;
        }
        
        .btn-danger {
            background: linear-gradient(135deg, var(--danger) 0%, #ff6b6b 100%);
            color: white;
        }
        
        .btn-success {
            background: linear-gradient(135deg, var(--success) 0%, #52b788 100%);
            color: white;
        }
        
        .btn-info {
            background: linear-gradient(135deg, var(--info) 0%, #6d9dc5 100%);
            color: white;
        }
        
        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 4px 12px rgba(0,0,0,0.15);
        }
        
        .action-buttons {
            display: flex;
            gap: 15px;
            margin-top: 25px;
            flex-wrap: wrap;
        }
        
        .file-list {
            list-style: none;
            margin-top: 20px;
        }
        
        .file-list li {
            padding: 15px;
            border-bottom: 1px solid #eee;
            display: flex;
            justify-content: space-between;
            align-items: center;
            transition: all 0.3s;
            border-radius: 8px;
        }
        
        .file-list li:hover {
            background-color: #f8f9fa;
        }
        
        .file-actions {
            display: flex;
            gap: 10px;
        }
        
        .storage-options {
            display: flex;
            gap: 20px;
            margin-bottom: 25px;
        }
        
        .storage-option {
            flex: 1;
            text-align: center;
            padding: 20px;
            border: 2px solid #ddd;
            border-radius: 12px;
            cursor: pointer;
            transition: all 0.3s;
        }
        
        .storage-option.active {
            border-color: var(--primary);
            background: linear-gradient(135deg, #f0f7f4 0%, #e8f4ee 100%);
            transform: translateY(-5px);
            box-shadow: 0 8px 20px rgba(0,0,0,0.1);
        }
        
        .storage-option i {
            font-size: 2.5rem;
            margin-bottom: 15px;
            color: var(--primary);
        }
        
        footer {
            text-align: center;
            padding: 25px;
            margin-top: 40px;
            color: #666;
            font-size: 0.9rem;
            border-top: 1px solid #e0e0e0;
        }
        
        .search-container {
            margin-bottom: 25px;
            display: flex;
            gap: 15px;
        }
        
        .search-container input {
            flex: 1;
            padding: 15px;
            border: 1px solid #ddd;
            border-radius: 8px;
            font-size: 1rem;
        }
        
        .search-filters {
            display: flex;
            gap: 15px;
            margin-bottom: 20px;
            flex-wrap: wrap;
        }
        
        .search-filter {
            padding: 10px 20px;
            background-color: var(--light);
            border-radius: 25px;
            cursor: pointer;
            font-size: 0.9rem;
            transition: all 0.3s;
            display: flex;
            align-items: center;
            gap: 5px;
        }
        
        .search-filter.active {
            background: linear-gradient(135deg, var(--primary) 0%, var(--primary-light) 100%);
            color: white;
        }
        
        .search-results {
            margin-top: 25px;
        }
        
        .result-item {
            padding: 20px;
            border-bottom: 1px solid #eee;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-radius: 8px;
            transition: all 0.3s;
            margin-bottom: 10px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.05);
        }
        
        .result-item:hover {
            transform: translateY(-3px);
            box-shadow: 0 4px 12px rgba(0,0,0,0.1);
        }
        
        .result-info {
            flex: 1;
        }
        
        .result-info h4 {
            margin-bottom: 8px;
            color: var(--primary);
            font-size: 1.2rem;
        }
        
        .result-info p {
            color: #666;
            font-size: 0.9rem;
            display: flex;
            gap: 15px;
        }
        
        .no-results {
            text-align: center;
            padding: 40px;
            color: #666;
        }
        
        .dashboard-cards {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 25px;
            margin-bottom: 30px;
        }
        
        .dashboard-card {
            background: white;
            border-radius: 12px;
            padding: 25px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.08);
            transition: all 0.3s;
            border-top: 4px solid var(--primary);
        }
        
        .dashboard-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 8px 25px rgba(0,0,0,0.12);
        }
        
        .card-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
        }
        
        .card-icon {
            width: 60px;
            height: 60px;
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.8rem;
            color: white;
        }
        
        .card-1 .card-icon { background: linear-gradient(135deg, var(--primary) 0%, var(--primary-light) 100%); }
        .card-2 .card-icon { background: linear-gradient(135deg, var(--secondary) 0%, var(--secondary-light) 100%); }
        .card-3 .card-icon { background: linear-gradient(135deg, var(--info) 0%, #6d9dc5 100%); }
        .card-4 .card-icon { background: linear-gradient(135deg, var(--success) 0%, #52b788 100%); }
        
        .card-value {
            font-size: 2.2rem;
            font-weight: 700;
            color: var(--dark);
            margin-bottom: 5px;
        }
        
        .card-label {
            color: #666;
            font-size: 0.9rem;
        }
        
        .recent-activity {
            background: white;
            border-radius: 12px;
            padding: 25px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.08);
        }
        
        .activity-list {
            list-style: none;
            margin-top: 20px;
        }
        
        .activity-item {
            display: flex;
            gap: 15px;
            padding: 15px 0;
            border-bottom: 1px solid #f0f0f0;
        }
        
        .activity-icon {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 1.2rem;
        }
        
        .activity-new { background-color: var(--success); }
        .activity-edit { background-color: var(--info); }
        .activity-print { background-color: var(--secondary); }
        
        .activity-content {
            flex: 1;
        }
        
        .activity-title {
            font-weight: 500;
            margin-bottom: 5px;
        }
        
        .activity-time {
            color: #666;
            font-size: 0.85rem;
        }
        
        .printer-options {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 20px;
            margin-top: 25px;
        }
        
        .printer-option {
            background: white;
            border-radius: 12px;
            padding: 25px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.08);
            text-align: center;
            transition: all 0.3s;
            border: 2px solid transparent;
        }
        
        .printer-option:hover {
            transform: translateY(-5px);
            box-shadow: 0 8px 25px rgba(0,0,0,0.12);
            border-color: var(--primary);
        }
        
        .printer-option i {
            font-size: 3rem;
            color: var(--primary);
            margin-bottom: 15px;
        }
        
        .printer-option h4 {
            margin-bottom: 10px;
            color: var(--dark);
        }
        
        .printer-option p {
            color: #666;
            font-size: 0.9rem;
            margin-bottom: 20px;
        }
        
        .print-preview {
            background: white;
            border-radius: 12px;
            padding: 25px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.08);
            margin-top: 25px;
        }
        
        .preview-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
            padding-bottom: 15px;
            border-bottom: 2px solid var(--light);
        }
        
        .preview-content {
            background: #f9f9f9;
            padding: 20px;
            border-radius: 8px;
            min-height: 400px;
        }
        
        @media (max-width: 1024px) {
            .main-content {
                grid-template-columns: 1fr;
            }
            
            .sidebar {
                display: none;
            }
        }
        
        @media (max-width: 768px) {
            .form-row {
                flex-direction: column;
                gap: 0;
            }
            
            .search-filters {
                flex-direction: column;
            }
            
            .action-buttons {
                flex-direction: column;
            }
            
            .nav-menu {
                display: none;
            }
            
            .dashboard-cards {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <header>
        <div class="container header-content">
            <div class="logo">
                <i class="fas fa-hand-holding-medical"></i>
                <h1>Hospital Alfredo da Matta</h1>
            </div>
            <ul class="nav-menu">
                <li><a href="#" class="nav-link" data-section="dashboard"><i class="fas fa-home"></i> Início</a></li>
                <li><a href="#" class="nav-link" data-section="help"><i class="fas fa-question-circle"></i> Ajuda</a></li>
                <li><a href="#" class="nav-link" data-section="settings"><i class="fas fa-cog"></i> Configurações</a></li>
            </ul>
            <div class="user-info">
                <div class="user-avatar">MJ</div>
                <span>Dr. Maria José</span>
            </div>
        </div>
    </header>

    <div class="container">
        <div class="main-content">
            <div class="sidebar">
                <ul class="sidebar-menu">
                    <li><a href="#" class="sidebar-link active" data-section="dashboard"><i class="fas fa-tachometer-alt"></i> Dashboard</a></li>
                    <li><a href="#" class="sidebar-link" data-section="new-form"><i class="fas fa-file-medical"></i> Nova Ficha</a></li>
                    <li><a href="#" class="sidebar-link" data-section="saved-forms"><i class="fas fa-folder-open"></i> Fichas Salvas</a></li>
                    <li><a href="#" class="sidebar-link" data-section="search"><i class="fas fa-search"></i> Pesquisar</a></li>
                    <li><a href="#" class="sidebar-link" data-section="upload"><i class="fas fa-upload"></i> Upload</a></li>
                    <li><a href="#" class="sidebar-link" data-section="generate-pdf"><i class="fas fa-file-pdf"></i> Gerar PDF</a></li>
                    <li><a href="#" class="sidebar-link" data-section="print"><i class="fas fa-print"></i> Imprimir</a></li>
                    <li><a href="#" class="sidebar-link" data-section="scan"><i class="fas fa-scanner"></i> Digitalizar</a></li>
                    <li><a href="#" class="sidebar-link" data-section="storage"><i class="fas fa-database"></i> Armazenamento</a></li>
                </ul>
            </div>

            <div class="content">
                <!-- Seção Dashboard -->
                <div id="dashboard" class="section active">
                    <div class="section-header">
                        <h2><i class="fas fa-tachometer-alt"></i> Dashboard</h2>
                        <div class="action-buttons">
                            <button class="btn btn-primary"><i class="fas fa-sync-alt"></i> Atualizar</button>
                        </div>
                    </div>
                    
                    <div class="dashboard-cards">
                        <div class="dashboard-card card-1">
                            <div class="card-header">
                                <div>
                                    <div class="card-value">142</div>
                                    <div class="card-label">Pacientes Ativos</div>
                                </div>
                                <div class="card-icon">
                                    <i class="fas fa-user-injured"></i>
                                </div>
                            </div>
                        </div>
                        
                        <div class="dashboard-card card-2">
                            <div class="card-header">
                                <div>
                                    <div class="card-value">24</div>
                                    <div class="card-label">Avaliações Hoje</div>
                                </div>
                                <div class="card-icon">
                                    <i class="fas fa-clipboard-check"></i>
                                </div>
                            </div>
                        </div>
                        
                        <div class="dashboard-card card-3">
                            <div class="card-header">
                                <div>
                                    <div class="card-value">78%</div>
                                    <div class="card-label">Taxa de Conclusão</div>
                                </div>
                                <div class="card-icon">
                                    <i class="fas fa-chart-line"></i>
                                </div>
                            </div>
                        </div>
                        
                        <div class="dashboard-card card-4">
                            <div class="card-header">
                                <div>
                                    <div class="card-value">12</div>
                                    <div class="card-label">Pendências</div>
                                </div>
                                <div class="card-icon">
                                    <i class="fas fa-exclamation-circle"></i>
                                </div>
                            </div>
                        </div>
                    </div>
                    
                    <div class="recent-activity">
                        <h3><i class="fas fa-history"></i> Atividade Recente</h3>
                        <ul class="activity-list">
                            <li class="activity-item">
                                <div class="activity-icon activity-new">
                                    <i class="fas fa-plus"></i>
                                </div>
                                <div class="activity-content">
                                    <div class="activity-title">Nova ficha criada para João Silva</div>
                                    <div class="activity-time">Há 15 minutos</div>
                                </div>
                            </li>
                            <li class="activity-item">
                                <div class="activity-icon activity-print">
                                    <i class="fas fa-print"></i>
                                </div>
                                <div class="activity-content">
                                    <div class="activity-title">Ficha de Maria Santos impressa</div>
                                    <div class="activity-time">Há 1 hora</div>
                                </div>
                            </li>
                            <li class="activity-item">
                                <div class="activity-icon activity-edit">
                                    <i class="fas fa-edit"></i>
                                </div>
                                <div class="activity-content">
                                    <div class="activity-title">Ficha de Pedro Almeida atualizada</div>
                                    <div class="activity-time">Há 2 horas</div>
                                </div>
                            </li>
                            <li class="activity-item">
                                <div class="activity-icon activity-new">
                                    <i class="fas fa-file-pdf"></i>
                                </div>
                                <div class="activity-content">
                                    <div class="activity-title">PDF gerado para Ana Costa</div>
                                    <div class="activity-time">Há 3 horas</div>
                                </div>
                            </li>
                        </ul>
                    </div>
                </div>

                <!-- Seção Nova Ficha -->
                <div id="new-form" class="section">
                    <div class="section-header">
                        <h2><i class="fas fa-file-medical"></i> Nova Ficha de Avaliação Neurológica</h2>
                        <div class="action-buttons">
                            <button class="btn btn-info"><i class="fas fa-bolt"></i> Preenchimento Rápido</button>
                        </div>
                    </div>
                    
                    <form id="evaluation-form">
                        <div class="form-section">
                            <h3><i class="fas fa-user"></i> Dados do Paciente</h3>
                            <div class="form-row">
                                <div class="form-group">
                                    <label for="patient-name"><i class="fas fa-signature"></i> Nome</label>
                                    <input type="text" id="patient-name" required>
                                </div>
                                <div class="form-group">
                                    <label for="patient-occupation"><i class="fas fa-briefcase"></i> Ocupação</label>
                                    <input type="text" id="patient-occupation">
                                </div>
                            </div>
                            <div class="form-row">
                                <div class="form-group">
                                    <label for="patient-municipality"><i class="fas fa-map-marker-alt"></i> Município</label>
                                    <input type="text" id="patient-municipality">
                                </div>
                                <div class="form-group">
                                    <label for="operational-classification"><i class="fas fa-stethoscope"></i> Classificação Operacional</label>
                                    <select id="operational-classification">
                                        <option value="PB">PB - Paucibacilar</option>
                                        <option value="MB">MB - Multibacilar</option>
                                    </select>
                                </div>
                            </div>
                            <div class="form-row">
                                <div class="form-group">
                                    <label for="start-date"><i class="fas fa-calendar-plus"></i> Data Início PQT-U</label>
                                    <input type="date" id="start-date">
                                </div>
                                <div class="form-group">
                                    <label for="end-date"><i class="fas fa-calendar-check"></i> Data Alta PQT-U</label>
                                    <input type="date" id="end-date">
                                </div>
                            </div>
                        </div>

                        <div class="form-section">
                            <h3><i class="fas fa-face-smile"></i> Avaliação da Face</h3>
                            <table class="evaluation-table">
                                <thead>
                                    <tr>
                                        <th>Queixas</th>
                                        <th>1ª Avaliação</th>
                                        <th>2ª Avaliação</th>
                                        <th>3ª Avaliação</th>
                                        <th>4ª Avaliação</th>
                                    </tr>
                                </thead>
                                <tbody>
                                    <tr>
                                        <td>Ressecamento (S/N)</td>
                                        <td><input type="text" class="small-input"></td>
                                        <td><input type="text" class="small-input"></td>
                                        <td><input type="text" class="small-input"></td>
                                        <td><input type="text" class="small-input"></td>
                                    </tr>
                                    <tr>
                                        <td>Ferida (S/N)</td>
                                        <td><input type="text" class="small-input"></td>
                                        <td><input type="text" class="small-input"></td>
                                        <td><input type="text" class="small-input"></td>
                                        <td><input type="text" class="small-input"></td>
                                    </tr>
                                    <tr>
                                        <td>Perfuração de septo (S/N)</td>
                                        <td><input type="text" class="small-input"></td>
                                        <td><input type="text" class="small-input"></td>
                                        <td><input type="text" class="small-input"></td>
                                        <td><input type="text" class="small-input"></td>
                                    </tr>
                                </tbody>
                            </table>
                        </div>

                        <div class="form-section">
                            <h3><i class="fas fa-eye"></i> Avaliação dos Olhos</h3>
                            <table class="evaluation-table">
                                <thead>
                                    <tr>
                                        <th>Queixas</th>
                                        <th>Direito</th>
                                        <th>Esquerdo</th>
                                    </tr>
                                </thead>
                                <tbody>
                                    <tr>
                                        <td>Diminuição da sensibilidade da córnea (S/N)</td>
                                        <td><input type="text" class="small-input"></td>
                                        <td><input type="text" class="small-input"></td>
                                    </tr>
                                    <tr>
                                        <td>Diminuição da força muscular das pálpebras superiores (S/N)</td>
                                        <td><input type="text" class="small-input"></td>
                                        <td><input type="text" class="small-input"></td>
                                    </tr>
                                    <tr>
                                        <td>Fecha olhos sem força (Fenda)</td>
                                        <td><input type="text" class="small-input"></td>
                                        <td><input type="text" class="small-input"></td>
                                    </tr>
                                    <tr>
                                        <td>Triquíase (S/N)</td>
                                        <td><input type="text" class="small-input"></td>
                                        <td><input type="text" class="small-input"></td>
                                    </tr>
                                    <tr>
                                        <td>Ectrópio (S/N)</td>
                                        <td><input type="text" class="small-input"></td>
                                        <td><input type="text" class="small-input"></td>
                                    </tr>
                                    <tr>
                                        <td>Opacidade da córnea central (S/N)</td>
                                        <td><input type="text" class="small-input"></td>
                                        <td><input type="text" class="small-input"></td>
                                    </tr>
                                    <tr>
                                        <td>Acuidade Visual (Anotação em decima)</td>
                                        <td><input type="text" class="small-input"></td>
                                        <td><input type="text" class="small-input"></td>
                                    </tr>
                                </tbody>
                            </table>
                        </div>

                        <div class="action-buttons">
                            <button type="button" class="btn btn-primary" id="save-form"><i class="fas fa-save"></i> Salvar Ficha</button>
                            <button type="button" class="btn btn-secondary" id="clear-form"><i class="fas fa-broom"></i> Limpar</button>
                            <button type="button" class="btn btn-accent" id="generate-pdf-btn"><i class="fas fa-file-pdf"></i> Gerar PDF</button>
                            <button type="button" class="btn btn-info" id="quick-print-btn"><i class="fas fa-print"></i> Impressão Rápida</button>
                        </div>
                    </form>
                </div>

                <!-- Seção Fichas Salvas -->
                <div id="saved-forms" class="section">
                    <div class="section-header">
                        <h2><i class="fas fa-folder-open"></i> Fichas Salvas</h2>
                        <div class="action-buttons">
                            <button class="btn btn-primary"><i class="fas fa-sync-alt"></i> Atualizar Lista</button>
                        </div>
                    </div>
                    <div class="storage-options">
                        <div class="storage-option active" data-storage="local">
                            <i class="fas fa-desktop"></i>
                            <h4>Armazenamento Local</h4>
                            <p>Arquivos salvos neste dispositivo</p>
                        </div>
                        <div class="storage-option" data-storage="cloud">
                            <i class="fas fa-cloud"></i>
                            <h4>Armazenamento em Nuvem</h4>
                            <p>Arquivos sincronizados na nuvem</p>
                        </div>
                    </div>
                    <ul class="file-list" id="saved-forms-list">
                        <li>
                            <div class="result-info">
                                <h4>João Silva</h4>
                                <p>
                                    <span><i class="fas fa-calendar"></i> 15/05/2024</span>
                                    <span><i class="fas fa-map-marker-alt"></i> Manaus</span>
                                    <span><i class="fas fa-stethoscope"></i> MB</span>
                                </p>
                            </div>
                            <div class="file-actions">
                                <button class="btn btn-primary"><i class="fas fa-edit"></i> Editar</button>
                                <button class="btn btn-secondary"><i class="fas fa-download"></i> Download</button>
                                <button class="btn btn-danger"><i class="fas fa-trash"></i> Excluir</button>
                            </div>
                        </li>
                        <li>
                            <div class="result-info">
                                <h4>Maria Santos</h4>
                                <p>
                                    <span><i class="fas fa-calendar"></i> 10/05/2024</span>
                                    <span><i class="fas fa-map-marker-alt"></i> Manaus</span>
                                    <span><i class="fas fa-stethoscope"></i> PB</span>
                                </p>
                            </div>
                            <div class="file-actions">
                                <button class="btn btn-primary"><i class="fas fa-edit"></i> Editar</button>
                                <button class="btn btn-secondary"><i class="fas fa-download"></i> Download</button>
                                <button class="btn btn-danger"><i class="fas fa-trash"></i> Excluir</button>
                            </div>
                        </li>
                    </ul>
                </div>

                <!-- Seção Pesquisa -->
                <div id="search" class="section">
                    <div class="section-header">
                        <h2><i class="fas fa-search"></i> Pesquisar Fichas</h2>
                        <div class="action-buttons">
                            <button class="btn btn-primary"><i class="fas fa-filter"></i> Filtros Avançados</button>
                        </div>
                    </div>
                    
                    <div class="search-container">
                        <input type="text" id="search-input" placeholder="Digite o nome do paciente, data ou município...">
                        <button class="btn btn-primary" id="search-button"><i class="fas fa-search"></i> Pesquisar</button>
                    </div>
                    
                    <div class="search-filters">
                        <div class="search-filter active" data-filter="all">
                            <i class="fas fa-layer-group"></i> Todos
                        </div>
                        <div class="search-filter" data-filter="name">
                            <i class="fas fa-user"></i> Por Nome
                        </div>
                        <div class="search-filter" data-filter="date">
                            <i class="fas fa-calendar"></i> Por Data
                        </div>
                        <div class="search-filter" data-filter="municipality">
                            <i class="fas fa-map-marker-alt"></i> Por Município
                        </div>
                        <div class="search-filter" data-filter="classification">
                            <i class="fas fa-stethoscope"></i> Por Classificação
                        </div>
                    </div>
                    
                    <div class="search-results" id="search-results">
                        <div class="no-results">
                            <i class="fas fa-search fa-3x" style="margin-bottom: 15px; color: #ccc;"></i>
                            <p>Use o campo de pesquisa acima para encontrar fichas.</p>
                        </div>
                    </div>
                </div>

                <!-- Seção Upload -->
                <div id="upload" class="section">
                    <div class="section-header">
                        <h2><i class="fas fa-upload"></i> Upload de Arquivo</h2>
                    </div>
                    <div class="form-group">
                        <label for="file-upload"><i class="fas fa-file-import"></i> Selecionar arquivo</label>
                        <input type="file" id="file-upload">
                    </div>
                    <div class="form-group">
                        <label for="storage-select"><i class="fas fa-database"></i> Local de Armazenamento</label>
                        <select id="storage-select">
                            <option value="local">Armazenamento Local</option>
                            <option value="cloud">Armazenamento em Nuvem</option>
                        </select>
                    </div>
                    <button class="btn btn-primary"><i class="fas fa-upload"></i> Fazer Upload</button>
                </div>

                <!-- Seção Gerar PDF -->
                <div id="generate-pdf" class="section">
                    <div class="section-header">
                        <h2><i class="fas fa-file-pdf"></i> Gerar PDF</h2>
                    </div>
                    <div class="form-group">
                        <label for="pdf-template"><i class="fas fa-palette"></i> Selecionar Modelo</label>
                        <select id="pdf-template">
                            <option value="default">Formulário Padrão</option>
                            <option value="simplified">Formulário Simplificado</option>
                            <option value="complete">Formulário Completo</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label for="pdf-forms"><i class="fas fa-file-medical"></i> Selecionar Ficha para Converter</label>
                        <select id="pdf-forms">
                            <option value="1">João Silva - 15/05/2024</option>
                            <option value="2">Maria Santos - 10/05/2024</option>
                            <option value="3">Pedro Almeida - 05/05/2024</option>
                        </select>
                    </div>
                    <button class="btn btn-primary"><i class="fas fa-file-pdf"></i> Gerar PDF</button>
                </div>

                <!-- Seção Imprimir -->
                <div id="print" class="section">
                    <div class="section-header">
                        <h2><i class="fas fa-print"></i> Imprimir</h2>
                    </div>
                    
                    <div class="printer-options">
                        <div class="printer-option">
                            <i class="fas fa-print"></i>
                            <h4>Impressão Rápida</h4>
                            <p>Imprime a ficha atual com formatação padrão</p>
                            <button class="btn btn-primary"><i class="fas fa-bolt"></i> Imprimir Agora</button>
                        </div>
                        
                        <div class="printer-option">
                            <i class="fas fa-cogs"></i>
                            <h4>Configurações de Impressão</h4>
                            <p>Personalize as opções de impressão</p>
                            <button class="btn btn-secondary"><i class="fas fa-sliders-h"></i> Configurar</button>
                        </div>
                        
                        <div class="printer-option">
                            <i class="fas fa-file-pdf"></i>
                            <h4>Salvar como PDF</h4>
                            <p>Gera um arquivo PDF para impressão posterior</p>
                            <button class="btn btn-accent"><i class="fas fa-save"></i> Salvar PDF</button>
                        </div>
                    </div>
                    
                    <div class="print-preview">
                        <div class="preview-header">
                            <h3><i class="fas fa-eye"></i> Prévia de Impressão</h3>
                            <button class="btn btn-primary"><i class="fas fa-print"></i> Imprimir</button>
                        </div>
                        <div class="preview-content">
                            <p>Prévia do documento a ser impresso aparecerá aqui.</p>
                        </div>
                    </div>
                </div>

                <!-- Seção Digitalizar -->
                <div id="scan" class="section">
                    <div class="section-header">
                        <h2><i class="fas fa-scanner"></i> Digitalizar Documento</h2>
                    </div>
                    <p>Conecte um scanner para digitalizar documentos diretamente para o sistema.</p>
                    <div class="form-group">
                        <label for="scanner-select"><i class="fas fa-cogs"></i> Selecionar Scanner</label>
                        <select id="scanner-select">
                            <option value="">Nenhum scanner detectado</option>
                        </select>
                    </div>
                    <button class="btn btn-primary" disabled><i class="fas fa-scanner"></i> Digitalizar</button>
                </div>

                <!-- Seção Armazenamento -->
                <div id="storage" class="section">
                    <div class="section-header">
                        <h2><i class="fas fa-database"></i> Configurações de Armazenamento</h2>
                    </div>
                    <div class="form-group">
                        <label for="default-storage"><i class="fas fa-hdd"></i> Armazenamento Padrão</label>
                        <select id="default-storage">
                            <option value="local">Armazenamento Local</option>
                            <option value="cloud">Armazenamento em Nuvem</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label for="cloud-service"><i class="fas fa-cloud"></i> Serviço de Nuvem</label>
                        <select id="cloud-service">
                            <option value="google">Google Drive</option>
                            <option value="dropbox">Dropbox</option>
                            <option value="onedrive">OneDrive</option>
                        </select>
                    </div>
                    <button class="btn btn-primary"><i class="fas fa-save"></i> Salvar Configurações</button>
                </div>
            </div>
        </div>
    </div>

    <footer>
        <p>Fundacao Hospitalar "Alfredo da Matta" - Departamento de Controle de Doenças e Epidemiologia</p>
        <p>© 2024 - Sistema de Avaliação Neurológica para Hanseníase</p>
    </footer>

    <script>
        document.addEventListener('DOMContentLoaded', function() {
            // Navegação entre seções
            const navLinks = document.querySelectorAll('.nav-link, .sidebar-link');
            const sections = document.querySelectorAll('.section');
            
            navLinks.forEach(link => {
                link.addEventListener('click', function(e) {
                    e.preventDefault();
                    
                    const targetSection = this.getAttribute('data-section');
                    
                    // Atualizar menu ativo
                    navLinks.forEach(l => l.classList.remove('active'));
                    this.classList.add('active');
                    
                    // Mostrar seção correspondente
                    sections.forEach(section => {
                        section.classList.remove('active');
                        if (section.id === targetSection) {
                            section.classList.add('active');
                        }
                    });
                });
            });
            
            // Alternar entre opções de armazenamento
            const storageOptions = document.querySelectorAll('.storage-option');
            storageOptions.forEach(option => {
                option.addEventListener('click', function() {
                    storageOptions.forEach(o => o.classList.remove('active'));
                    this.classList.add('active');
                });
            });
            
            // Filtros de pesquisa
            const searchFilters = document.querySelectorAll('.search-filter');
            searchFilters.forEach(filter => {
                filter.addEventListener('click', function() {
                    searchFilters.forEach(f => f.classList.remove('active'));
                    this.classList.add('active');
                });
            });
            
            // Salvar formulário
            document.getElementById('save-form').addEventListener('click', function() {
                const patientName = document.getElementById('patient-name').value;
                
                if (!patientName) {
                    alert('Por favor, preencha o nome do paciente.');
                    return;
                }
                
                // Aqui você implementaria a lógica para salvar os dados
                alert(`Ficha de ${patientName} salva com sucesso!`);
                
                // Em uma implementação real, você salvaria os dados no localStorage
                // ou enviaria para um servidor
            });
            
            // Limpar formulário
            document.getElementById('clear-form').addEventListener('click', function() {
                if (confirm('Tem certeza que deseja limpar o formulário? Todos os dados preenchidos serão perdidos.')) {
                    document.getElementById('evaluation-form').reset();
                }
            });
            
            // Gerar PDF
            document.getElementById('generate-pdf-btn').addEventListener('click', function() {
                const patientName = document.getElementById('patient-name').value;
                
                if (!patientName) {
                    alert('Por favor, preencha o nome do paciente antes de gerar o PDF.');
                    return;
                }
                
                // Em uma implementação real, você usaria a biblioteca jsPDF para gerar o PDF
                alert(`PDF para ${patientName} será gerado.`);
                
                // Simulando o download do PDF
                const link = document.createElement('a');
                link.href = '#'; // Em implementação real, seria a URL do PDF
                link.download = `Ficha_${patientName.replace(/\s+/g, '_')}_${new Date().toISOString().slice(0, 10)}.pdf`;
                link.click();
            });
            
            // Impressão rápida
            document.getElementById('quick-print-btn').addEventListener('click', function() {
                const patientName = document.getElementById('patient-name').value;
                
                if (!patientName) {
                    alert('Por favor, preencha o nome do paciente antes de imprimir.');
                    return;
                }
                
                // Simulação de impressão
                alert(`Iniciando impressão da ficha de ${patientName}...`);
                // Em uma implementação real, você chamaria a API de impressão do navegador
                // window.print();
            });
            
            // Pesquisar fichas
            document.getElementById('search-button').addEventListener('click', function() {
                const searchTerm = document.getElementById('search-input').value.trim();
                const activeFilter = document.querySelector('.search-filter.active').getAttribute('data-filter');
                
                if (!searchTerm) {
                    alert('Por favor, digite um termo para pesquisar.');
                    return;
                }
                
                // Simulação de resultados de pesquisa
                const resultsContainer = document.getElementById('search-results');
                resultsContainer.innerHTML = '';
                
                // Dados de exemplo (em uma aplicação real, estes dados viriam de uma base de dados)
                const sampleResults = [
                    { name: 'João Silva', date: '2024-05-15', municipality: 'Manaus', classification: 'MB' },
                    { name: 'Maria Santos', date: '2024-05-10', municipality: 'Manaus', classification: 'PB' },
                    { name: 'Pedro Almeida', date: '2024-05-05', municipality: 'Parintins', classification: 'MB' },
                    { name: 'Ana Costa', date: '2024-04-28', municipality: 'Itacoatiara', classification: 'PB' }
                ];
                
                // Filtrar resultados com base no termo de pesquisa e filtro ativo
                const filteredResults = sampleResults.filter(result => {
                    if (activeFilter === 'all') {
                        return Object.values(result).some(value => 
                            value.toString().toLowerCase().includes(searchTerm.toLowerCase())
                        );
                    } else {
                        return result[activeFilter].toString().toLowerCase().includes(searchTerm.toLowerCase());
                    }
                });
                
                // Exibir resultados
                if (filteredResults.length > 0) {
                    filteredResults.forEach(result => {
                        const resultItem = document.createElement('div');
                        resultItem.className = 'result-item';
                        resultItem.innerHTML = `
                            <div class="result-info">
                                <h4>${result.name}</h4>
                                <p>
                                    <span><i class="fas fa-calendar"></i> ${result.date}</span>
                                    <span><i class="fas fa-map-marker-alt"></i> ${result.municipality}</span>
                                    <span><i class="fas fa-stethoscope"></i> ${result.classification}</span>
                                </p>
                            </div>
                            <div class="file-actions">
                                <button class="btn btn-primary"><i class="fas fa-edit"></i> Abrir</button>
                                <button class="btn btn-secondary"><i class="fas fa-file-pdf"></i> PDF</button>
                                <button class="btn btn-info"><i class="fas fa-print"></i> Imprimir</button>
                            </div>
                        `;
                        resultsContainer.appendChild(resultItem);
                    });
                } else {
                    resultsContainer.innerHTML = `
                        <div class="no-results">
                            <i class="fas fa-search fa-3x" style="margin-bottom: 15px; color: #ccc;"></i>
                            <p>Nenhuma ficha encontrada para "${searchTerm}"</p>
                        </div>
                    `;
                }
            });
        });
    </script>
</body>
</html>
