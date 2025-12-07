<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>mi-sitio-web - GitHub</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif;
        }
        
        body {
            background-color: #0d1117;
            color: #c9d1d9;
            line-height: 1.5;
        }
        
        .container {
            display: flex;
            min-height: 100vh;
        }
        
        /* Sidebar */
        .sidebar {
            width: 280px;
            background-color: #010409;
            border-right: 1px solid #30363d;
            padding: 20px 0;
            position: fixed;
            height: 100vh;
            overflow-y: auto;
        }
        
        .repo-header {
            padding: 0 20px 20px;
            border-bottom: 1px solid #30363d;
            margin-bottom: 20px;
        }
        
        .repo-title {
            display: flex;
            align-items: center;
            margin-bottom: 10px;
        }
        
        .repo-title i {
            margin-right: 8px;
            color: #7d8590;
        }
        
        .repo-name {
            font-weight: 600;
            color: #c9d1d9;
            font-size: 16px;
        }
        
        .repo-name span {
            color: #7d8590;
        }
        
        .repo-nav {
            list-style: none;
        }
        
        .repo-nav li {
            margin-bottom: 2px;
        }
        
        .repo-nav a {
            display: flex;
            align-items: center;
            padding: 8px 20px;
            color: #c9d1d9;
            text-decoration: none;
            font-size: 14px;
            border-radius: 6px;
            transition: background-color 0.2s;
        }
        
        .repo-nav a:hover {
            background-color: #161b22;
        }
        
        .repo-nav a.active {
            background-color: #161b22;
            font-weight: 600;
        }
        
        .repo-nav i {
            margin-right: 10px;
            width: 16px;
            text-align: center;
        }
        
        .repo-nav .count {
            margin-left: auto;
            background-color: #30363d;
            color: #c9d1d9;
            padding: 2px 6px;
            border-radius: 12px;
            font-size: 12px;
        }
        
        /* Main content */
        .main-content {
            flex: 1;
            margin-left: 280px;
            padding: 20px 40px;
            max-width: calc(100% - 280px);
        }
        
        .header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
            padding-bottom: 15px;
            border-bottom: 1px solid #30363d;
        }
        
        .breadcrumb {
            display: flex;
            align-items: center;
        }
        
        .breadcrumb a {
            color: #58a6ff;
            text-decoration: none;
            font-size: 14px;
        }
        
        .breadcrumb a:hover {
            text-decoration: underline;
        }
        
        .breadcrumb .separator {
            margin: 0 5px;
            color: #7d8590;
        }
        
        .file-name {
            font-size: 24px;
            font-weight: 600;
            color: #c9d1d9;
            margin-top: 5px;
        }
        
        .edit-tabs {
            display: flex;
            border-bottom: 1px solid #30363d;
            margin-bottom: 20px;
        }
        
        .tab {
            padding: 10px 16px;
            background: none;
            border: none;
            color: #c9d1d9;
            font-size: 14px;
            cursor: pointer;
            position: relative;
        }
        
        .tab.active {
            font-weight: 600;
        }
        
        .tab.active::after {
            content: '';
            position: absolute;
            bottom: -1px;
            left: 0;
            right: 0;
            height: 2px;
            background-color: #f78166;
        }
        
        .editor-container {
            background-color: #0d1117;
            border: 1px solid #30363d;
            border-radius: 6px;
            overflow: hidden;
            margin-bottom: 20px;
        }
        
        .editor-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 10px 16px;
            background-color: #161b22;
            border-bottom: 1px solid #30363d;
        }
        
        .editor-title {
            font-weight: 600;
            font-size: 14px;
        }
        
        .editor-options {
            display: flex;
            align-items: center;
            gap: 15px;
        }
        
        .editor-options select {
            background-color: #21262d;
            color: #c9d1d9;
            border: 1px solid #30363d;
            border-radius: 4px;
            padding: 4px 8px;
            font-size: 12px;
        }
        
        .editor-body {
            min-height: 400px;
        }
        
        textarea {
            width: 100%;
            min-height: 400px;
            background-color: #0d1117;
            color: #c9d1d9;
            border: none;
            padding: 16px;
            font-family: 'Monaco', 'Menlo', 'Ubuntu Mono', monospace;
            font-size: 14px;
            line-height: 1.5;
            resize: vertical;
            outline: none;
        }
        
        textarea::placeholder {
            color: #7d8590;
        }
        
        .preview-container {
            padding: 20px;
            background-color: #0d1117;
            border: 1px solid #30363d;
            border-radius: 6px;
            min-height: 400px;
            display: none;
        }
        
        .preview-container.active {
            display: block;
        }
        
        .preview-title {
            font-size: 18px;
            font-weight: 600;
            margin-bottom: 15px;
            color: #c9d1d9;
        }
        
        .markdown-body {
            font-size: 14px;
        }
        
        .markdown-body h1, .markdown-body h2 {
            border-bottom: 1px solid #30363d;
            padding-bottom: 10px;
            margin-bottom: 15px;
        }
        
        .button-group {
            display: flex;
            justify-content: flex-end;
            gap: 10px;
            margin-top: 20px;
        }
        
        .btn {
            padding: 8px 16px;
            border-radius: 6px;
            font-size: 14px;
            font-weight: 600;
            cursor: pointer;
            border: 1px solid transparent;
            transition: all 0.2s;
        }
        
        .btn-cancel {
            background-color: #21262d;
            color: #c9d1d9;
            border-color: #30363d;
        }
        
        .btn-cancel:hover {
            background-color: #30363d;
            border-color: #7d8590;
        }
        
        .btn-commit {
            background-color: #238636;
            color: white;
            border-color: #2ea043;
        }
        
        .btn-commit:hover {
            background-color: #2ea043;
        }
        
        .commit-message {
            margin-top: 15px;
            padding: 10px;
            background-color: #161b22;
            border: 1px solid #30363d;
            border-radius: 6px;
            width: 100%;
            color: #c9d1d9;
            font-size: 14px;
        }
        
        .commit-options {
            margin-top: 15px;
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .checkbox-label {
            display: flex;
            align-items: center;
            font-size: 14px;
            color: #7d8590;
        }
        
        /* Responsive */
        @media (max-width: 1024px) {
            .sidebar {
                width: 240px;
            }
            
            .main-content {
                margin-left: 240px;
                max-width: calc(100% - 240px);
            }
        }
        
        @media (max-width: 768px) {
            .sidebar {
                position: relative;
                width: 100%;
                height: auto;
            }
            
            .main-content {
                margin-left: 0;
                max-width: 100%;
                padding: 20px;
            }
            
            .container {
                flex-direction: column;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <!-- Sidebar -->
        <nav class="sidebar">
            <div class="repo-header">
                <div class="repo-title">
                    <i class="fas fa-book"></i>
                    <div class="repo-name">geneissid / <span>mi-sitio-web</span></div>
                </div>
            </div>
            
            <ul class="repo-nav">
                <li><a href="#" class="active"><i class="fas fa-code"></i> Código</a></li>
                <li><a href="#"><i class="fas fa-list"></i> Cuestiones <span class="count">1</span></a></li>
                <li><a href="#"><i class="fas fa-code-pull-request"></i> Solicitudes de pull <span class="count">0</span></a></li>
                <li><a href="#"><i class="fas fa-play"></i> Acciones</a></li>
                <li><a href="#"><i class="fas fa-project-diagram"></i> Proyectos</a></li>
                <li><a href="#"><i class="fas fa-book"></i> Wiki</a></li>
                <li><a href="#"><i class="fas fa-shield-alt"></i> Seguridad</a></li>
                <li><a href="#"><i class="fas fa-lightbulb"></i> Ideas</a></li>
                <li><a href="#"><i class="fas fa-cog"></i> Configuración</a></li>
            </ul>
        </nav>
        
        <!-- Main content -->
        <main class="main-content">
            <div class="header">
                <div>
                    <div class="breadcrumb">
                        <a href="#">mi-sitio-web</a>
                        <span class="separator">/</span>
                        <a href="#">principal</a>
                    </div>
                    <div class="file-name">README.md</div>
                </div>
            </div>
            
            <div class="edit-tabs">
                <button class="tab active" id="edit-tab">
                    <i class="fas fa-pencil-alt"></i> Editar archivo
                </button>
                <button class="tab" id="preview-tab">
                    <i class="fas fa-eye"></i> Vista previa
                </button>
            </div>
            
            <div class="editor-container" id="editor-container">
                <div class="editor-header">
                    <div class="editor-title">README.md</div>
                    <div class="editor-options">
                        <select id="wrap-option">
                            <option value="no-wrap">Sin envolver</option>
                            <option value="wrap">Envolver líneas</option>
                        </select>
                        <select id="spaces-option">
                            <option value="spaces">Espacios</option>
                            <option value="tabs">Tabulaciones</option>
                        </select>
                    </div>
                </div>
                <div class="editor-body">
                    <textarea id="markdown-editor" placeholder="# mi-sitio-web

Este es el repositorio de mi sitio web personal.

## Descripción

Este proyecto contiene el código fuente de mi sitio web personal, construido con tecnologías modernas.

## Características

- Diseño responsivo
- Optimizado para rendimiento
- Integración con APIs externas
- Sistema de blog incorporado

## Instalación

```bash
git clone https://github.com/geneissid/mi-sitio-web.git
cd mi-sitio-web
npm install
npm start
