ai image 
Action: file_editor create /app/index.html --file-text "<!DOCTYPE html>
<html lang=\"en\">
<head>
    <meta charset=\"UTF-8\">
    <meta name=\"viewport\" content=\"width=device-width, initial-scale=1.0\">
    <title>AI Image Studio</title>
    <link rel=\"stylesheet\" href=\"https://cdnjs.cloudflare.com/ajax/libs/lucide/0.263.1/lucide.min.css\">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=Inter:wght@400;500;600&display=swap');

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Inter', sans-serif;
            background: linear-gradient(135deg, #f5f7fa 0%, #e8ecf4 100%);
            min-height: 100vh;
        }

        .app-container {
            min-height: 100vh;
        }

        .hero-section {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            padding: 4rem 2rem;
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
        }

        .hero-content {
            max-width: 1200px;
            margin: 0 auto;
            text-align: center;
            color: white;
        }

        .hero-icon {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            width: 80px;
            height: 80px;
            background: rgba(255, 255, 255, 0.2);
            backdrop-filter: blur(10px);
            border-radius: 20px;
            margin-bottom: 1.5rem;
        }

        .hero-title {
            font-family: 'Space Grotesk', sans-serif;
            font-size: 3rem;
            font-weight: 700;
            margin-bottom: 1rem;
            text-shadow: 0 2px 10px rgba(0, 0, 0, 0.2);
        }

        .hero-subtitle {
            font-size: 1.125rem;
            opacity: 0.95;
        }

        .main-content {
            max-width: 1200px;
            margin: -3rem auto 0;
            padding: 0 2rem 4rem;
            position: relative;
            z-index: 1;
        }

        .tabs-container {
            margin-bottom: 3rem;
        }

        .tabs-list {
            background: white;
            padding: 0.5rem;
            border-radius: 12px;
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
            display: inline-flex;
            gap: 0.5rem;
        }

        .tab-button {
            background: transparent;
            border: none;
            padding: 0.75rem 1.5rem;
            border-radius: 8px;
            font-size: 1rem;
            font-weight: 600;
            cursor: pointer;
            transition: background-color 0.2s;
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .tab-button:hover {
            background: #f3f4f6;
        }

        .tab-button.active {
            background: #667eea;
            color: white;
        }

        .tab-content {
            display: none;
        }

        .tab-content.active {
            display: block;
        }

        .action-card {
            background: white;
            border-radius: 16px;
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
            padding: 2rem;
            margin-top: 1.5rem;
        }

        .card-title {
            font-size: 1.5rem;
            font-weight: 700;
            margin-bottom: 0.5rem;
            color: #1f2937;
        }

        .card-description {
            font-size: 0.875rem;
            color: #6b7280;
            margin-bottom: 1.5rem;
        }

        .generate-form {
            display: flex;
            flex-direction: column;
            gap: 1rem;
        }

        .prompt-input {
            width: 100%;
            resize: vertical;
            font-size: 1rem;
            border-radius: 12px;
            border: 2px solid #e5e7eb;
            padding: 1rem;
            font-family: 'Inter', sans-serif;
            transition: border-color 0.2s, box-shadow 0.2s;
        }

        .prompt-input:focus {
            border-color: #667eea;
            box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
            outline: none;
        }

        .btn {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            font-weight: 600;
            padding: 1.25rem 2rem;
            font-size: 1rem;
            border-radius: 12px;
            border: none;
            cursor: pointer;
            transition: transform 0.2s, box-shadow 0.2s;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 0.5rem;
        }

        .btn:hover:not(:disabled) {
            transform: translateY(-2px);
            box-shadow: 0 8px 25px rgba(102, 126, 234, 0.3);
        }

        .btn:disabled {
            opacity: 0.6;
            cursor: not-allowed;
        }

        .upload-area {
            border: 3px dashed #d1d5db;
            border-radius: 16px;
            padding: 3rem 2rem;
            text-align: center;
            transition: border-color 0.3s, background-color 0.3s;
            background: #f9fafb;
            cursor: pointer;
        }

        .upload-area:hover {
            border-color: #667eea;
            background: #f5f7ff;
        }

        .upload-text {
            font-size: 1rem;
            font-weight: 600;
            color: #374151;
            margin: 1rem 0 0.5rem;
        }

        .upload-subtext {
            font-size: 0.875rem;
            color: #6b7280;
        }

        .file-input {
            display: none;
        }

        .gallery-section {
            margin-top: 4rem;
        }

        .gallery-title {
            font-family: 'Space Grotesk', sans-serif;
            font-size: 2rem;
            font-weight: 700;
            color: #1f2937;
            margin-bottom: 2rem;
        }

        .loading-state, .empty-state {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 4rem 2rem;
            color: #6b7280;
        }

        .empty-text {
            font-size: 1.25rem;
            font-weight: 600;
            color: #374151;
            margin: 1rem 0 0.5rem;
        }

        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 2rem;
        }

        .image-card {
            background: white;
            border-radius: 16px;
            overflow: hidden;
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
            transition: transform 0.3s, box-shadow 0.3s;
        }

        .image-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 8px 30px rgba(0, 0, 0, 0.12);
        }

        .image-wrapper {
            position: relative;
            width: 100%;
            padding-bottom: 100%;
            overflow: hidden;
            background: #f3f4f6;
        }

        .gallery-image {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .image-overlay {
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(0, 0, 0, 0.6);
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 0.75rem;
            opacity: 0;
            transition: opacity 0.3s;
        }

        .image-card:hover .image-overlay {
            opacity: 1;
        }

        .overlay-button {
            padding: 0.5rem 1rem;
            border-radius: 8px;
            border: none;
            cursor: pointer;
            font-weight: 600;
            transition: transform 0.2s;
        }

        .overlay-button:hover {
            transform: scale(1.1);
        }

        .btn-download {
            background: white;
            color: #1f2937;
        }

        .btn-delete {
            background: #ef4444;
            color: white;
        }

        .image-info {
            padding: 1rem;
        }

        .image-filename {
            font-weight: 600;
            color: #1f2937;
            font-size: 0.875rem;
            margin-bottom: 0.5rem;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
        }

        .image-prompt {
            font-size: 0.75rem;
            color: #6b7280;
            margin-bottom: 0.75rem;
            display: -webkit-box;
            -webkit-line-clamp: 2;
            -webkit-box-orient: vertical;
            overflow: hidden;
        }

        .image-badge {
            display: inline-block;
            padding: 0.25rem 0.75rem;
            border-radius: 20px;
            font-size: 0.75rem;
            font-weight: 600;
            text-transform: capitalize;
        }

        .badge-generated {
            background: #dbeafe;
            color: #1e40af;
        }

        .badge-uploaded {
            background: #d1fae5;
            color: #065f46;
        }

        .toast {
            position: fixed;
            bottom: 2rem;
            right: 2rem;
            background: white;
            padding: 1rem 1.5rem;
            border-radius: 12px;
            box-shadow: 0 8px 30px rgba(0, 0, 0, 0.15);
            display: flex;
            align-items: center;
            gap: 0.75rem;
            z-index: 1000;
            animation: slideIn 0.3s ease-out;
        }

        @keyframes slideIn {
            from {
                transform: translateX(400px);
                opacity: 0;
            }
            to {
                transform: translateX(0);
                opacity: 1;
            }
        }

        .toast.error {
            border-left: 4px solid #ef4444;
        }

        .toast.success {
            border-left: 4px solid #10b981;
        }

        .toast.info {
            border-left: 4px solid #3b82f6;
        }

        .spinner {
            border: 3px solid #f3f4f6;
            border-top: 3px solid #667eea;
            border-radius: 50%;
            width: 24px;
            height: 24px;
            animation: spin 1s linear infinite;
        }

        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }

        @media (max-width: 768px) {
            .hero-title {
                font-size: 2rem;
            }

            .gallery-grid {
                grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
                gap: 1.5rem;
            }
        }
    </style>
</head>
<body>
    <div class=\"app-container\">
        <div class=\"hero-section\">
            <div class=\"hero-content\">
                <div class=\"hero-icon\" data-testid=\"hero-icon\">
                    <svg width=\"48\" height=\"48\" viewBox=\"0 0 24 24\" fill=\"none\" stroke=\"currentColor\" stroke-width=\"2\">
                        <rect x=\"3\" y=\"3\" width=\"18\" height=\"18\" rx=\"2\" ry=\"2\"></rect>
                        <circle cx=\"8.5\" cy=\"8.5\" r=\"1.5\"></circle>
                        <polyline points=\"21 15 16 10 5 21\"></polyline>
                    </svg>
                </div>
                <h1 class=\"hero-title\" data-testid=\"hero-title\">AI Image Studio</h1>
                <p class=\"hero-subtitle\" data-testid=\"hero-subtitle\">
                    Generate stunning images with AI or upload your own creations
                </p>
            </div>
        </div>

        <div class=\"main-content\">
            <div class=\"tabs-container\">
                <div class=\"tabs-list\" data-testid=\"tabs-list\">
                    <button class=\"tab-button active\" data-tab=\"generate\" data-testid=\"generate-tab\">
                        <svg width=\"16\" height=\"16\" viewBox=\"0 0 24 24\" fill=\"none\" stroke=\"currentColor\" stroke-width=\"2\">
                            <path d=\"M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z\"></path>
                        </svg>
                        Generate
                    </button>
                    <button class=\"tab-button\" data-tab=\"upload\" data-testid=\"upload-tab\">
                        <svg width=\"16\" height=\"16\" viewBox=\"0 0 24 24\" fill=\"none\" stroke=\"currentColor\" stroke-width=\"2\">
                            <path d=\"M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4\"></path>
                            <polyline points=\"17 8 12 3 7 8\"></polyline>
                            <line x1=\"12\" y1=\"3\" x2=\"12\" y2=\"15\"></line>
                        </svg>
                        Upload
                    </button>
                </div>

                <div class=\"tab-content active\" data-tab-content=\"generate\" data-testid=\"generate-content\">
                    <div class=\"action-card\">
                        <h2 class=\"card-title\" data-testid=\"generate-card-title\">Generate AI Image</h2>
                        <p class=\"card-description\" data-testid=\"generate-card-description\">
                            Describe what you want to see and let AI create it
                        </p>
                        <div class=\"generate-form\">
                            <textarea 
                                id=\"promptInput\"
                                data-testid=\"prompt-input\"
                                class=\"prompt-input\" 
                                rows=\"4\" 
                                placeholder=\"A serene landscape with mountains and a lake at sunset...\"></textarea>
                            <button id=\"generateBtn\" data-testid=\"generate-button\" class=\"btn\">
                                <svg width=\"18\" height=\"18\" viewBox=\"0 0 24 24\" fill=\"none\" stroke=\"currentColor\" stroke-width=\"2\">
                                    <path d=\"M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z\"></path>
                                </svg>
                                Generate Image
                            </button>
                        </div>
                    </div>
                </div>

                <div class=\"tab-content\" data-tab-content=\"upload\" data-testid=\"upload-content\">
                    <div class=\"action-card\">
                        <h2 class=\"card-title\" data-testid=\"upload-card-title\">Upload Image</h2>
                        <p class=\"card-description\" data-testid=\"upload-card-description\">
                            Upload your own images to the gallery
                        </p>
                        <label for=\"fileInput\" class=\"upload-area\" data-testid=\"upload-label\">
                            <svg width=\"48\" height=\"48\" viewBox=\"0 0 24 24\" fill=\"none\" stroke=\"#9ca3af\" stroke-width=\"2\">
                                <path d=\"M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4\"></path>
                                <polyline points=\"17 8 12 3 7 8\"></polyline>
                                <line x1=\"12\" y1=\"3\" x2=\"12\" y2=\"15\"></line>
                            </svg>
                            <p class=\"upload-text\">Click to upload or drag and drop</p>
                            <p class=\"upload-subtext\">PNG, JPG, WebP (Max 10MB)</p>
                        </label>
                        <input 
                            type=\"file\" 
                            id=\"fileInput\"
                            data-testid=\"file-input\"
                            class=\"file-input\" 
                            accept=\"image/*\">
                    </div>
                </div>
            </div>

            <div class=\"gallery-section\">
                <h2 class=\"gallery-title\" data-testid=\"gallery-title\">Image Gallery</h2>
                <div id=\"galleryContainer\" data-testid=\"gallery-grid\"></div>
            </div>
        </div>
    </div>

    <script>
        const API_URL = 'https://imgxchange.preview.emergentagent.com/api';

        // Tab switching
        document.querySelectorAll('.tab-button').forEach(button => {
            button.addEventListener('click', () => {
                const tabName = button.getAttribute('data-tab');
                
                // Update active button
                document.querySelectorAll('.tab-button').forEach(btn => btn.classList.remove('active'));
                button.classList.add('active');
                
                // Update active content
                document.querySelectorAll('.tab-content').forEach(content => content.classList.remove('active'));
                document.querySelector(`[data-tab-content=\"${tabName}\"]`).classList.add('active');
            });
        });

        // Toast notification
        function showToast(message, type = 'info') {
            const toast = document.createElement('div');
            toast.className = `toast ${type}`;
            toast.textContent = message;
            document.body.appendChild(toast);
            
            setTimeout(() => {
                toast.remove();
            }, 3000);
        }

        // Fetch and display images
        async function fetchImages() {
            try {
                const container = document.getElementById('galleryContainer');
                container.innerHTML = '<div class=\"loading-state\" data-testid=\"loading-state\"><div class=\"spinner\"></div><p>Loading images...</p></div>';
                
                const response = await fetch(`${API_URL}/images`);
                const images = await response.json();
                
                if (images.length === 0) {
                    container.innerHTML = `
                        <div class=\"empty-state\" data-testid=\"empty-state\">
                            <svg width=\"64\" height=\"64\" viewBox=\"0 0 24 24\" fill=\"none\" stroke=\"#d1d5db\" stroke-width=\"2\">
                                <rect x=\"3\" y=\"3\" width=\"18\" height=\"18\" rx=\"2\" ry=\"2\"></rect>
                                <circle cx=\"8.5\" cy=\"8.5\" r=\"1.5\"></circle>
                                <polyline points=\"21 15 16 10 5 21\"></polyline>
                            </svg>
                            <p class=\"empty-text\">No images yet</p>
                            <p class=\"upload-subtext\">Generate or upload your first image to get started</p>
                        </div>
                    `;
                } else {
                    container.innerHTML = '<div class=\"gallery-grid\"></div>';
                    const grid = container.querySelector('.gallery-grid');
                    
                    images.forEach(image => {
                        const card = document.createElement('div');
                        card.className = 'image-card';
                        card.setAttribute('data-testid', `image-card-${image.id}`);
                        
                        card.innerHTML = `
                            <div class=\"image-wrapper\">
                                <img 
                                    src=\"data:image/png;base64,${image.image_base64}\" 
                                    alt=\"${image.prompt || image.filename}\"
                                    class=\"gallery-image\"
                                    data-testid=\"gallery-image-${image.id}\">
                                <div class=\"image-overlay\">
                                    <button class=\"overlay-button btn-download\" data-testid=\"download-button-${image.id}\" data-image-id=\"${image.id}\" data-filename=\"${image.filename}\">
                                        <svg width=\"16\" height=\"16\" viewBox=\"0 0 24 24\" fill=\"none\" stroke=\"currentColor\" stroke-width=\"2\">
                                            <path d=\"M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4\"></path>
                                            <polyline points=\"7 10 12 15 17 10\"></polyline>
                                            <line x1=\"12\" y1=\"15\" x2=\"12\" y2=\"3\"></line>
                                        </svg>
                                    </button>
                                    <button class=\"overlay-button btn-delete\" data-testid=\"delete-button-${image.id}\" data-image-id=\"${image.id}\">
                                        <svg width=\"16\" height=\"16\" viewBox=\"0 0 24 24\" fill=\"none\" stroke=\"currentColor\" stroke-width=\"2\">
                                            <polyline points=\"3 6 5 6 21 6\"></polyline>
                                            <path d=\"M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6m3 0V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2\"></path>
                                        </svg>
                                    </button>
                                </div>
                            </div>
                            <div class=\"image-info\">
                                <p class=\"image-filename\" data-testid=\"filename-${image.id}\">${image.filename}</p>
                                ${image.prompt ? `<p class=\"image-prompt\" data-testid=\"prompt-${image.id}\">${image.prompt}</p>` : ''}
                                <span class=\"image-badge badge-${image.source}\" data-testid=\"badge-${image.id}\">${image.source}</span>
                            </div>
                        `;
                        
                        grid.appendChild(card);
                    });
                    
                    // Add event listeners to buttons
                    document.querySelectorAll('.btn-download').forEach(btn => {
                        btn.addEventListener('click', () => {
                            downloadImage(btn.getAttribute('data-image-id'), btn.getAttribute('data-filename'));
                        });
                    });
                    
                    document.querySelectorAll('.btn-delete').forEach(btn => {
                        btn.addEventListener('click', () => {
                            deleteImage(btn.getAttribute('data-image-id'));
                        });
                    });
                }
            } catch (error) {
                console.error('Error fetching images:', error);
                showToast('Failed to load images', 'error');
            }
        }

        // Generate image
        document.getElementById('generateBtn').addEventListener('click', async () => {
            const promptInput = document.getElementById('promptInput');
            const prompt = promptInput.value.trim();
            
            if (!prompt) {
                showToast('Please enter a prompt', 'error');
                return;
            }
            
            const btn = document.getElementById('generateBtn');
            btn.disabled = true;
            btn.innerHTML = '<div class=\"spinner\"></div> Generating...';
            
            showToast('Generating image... This may take up to 1 minute', 'info');
            
            try {
                const response = await fetch(`${API_URL}/generate`, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify({ prompt })
                });
                
                if (!response.ok) {
                    const error = await response.json();
                    throw new Error(error.detail || 'Failed to generate image');
                }
                
                showToast('Image generated successfully!', 'success');
                promptInput.value = '';
                await fetchImages();
            } catch (error) {
                console.error('Error generating image:', error);
                showToast(error.message, 'error');
            } finally {
                btn.disabled = false;
                btn.innerHTML = `
                    <svg width=\"18\" height=\"18\" viewBox=\"0 0 24 24\" fill=\"none\" stroke=\"currentColor\" stroke-width=\"2\">
                        <path d=\"M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z\"></path>
                    </svg>
                    Generate Image
                `;
            }
        });

        // Upload image
        document.getElementById('fileInput').addEventListener('change', async (event) => {
            const file = event.target.files[0];
            if (!file) return;
            
            try {
                const formData = new FormData();
                formData.append('file', file);
                
                const response = await fetch(`${API_URL}/upload`, {
                    method: 'POST',
                    body: formData
                });
                
                if (!response.ok) {
                    throw new Error('Failed to upload image');
                }
                
                showToast('Image uploaded successfully!', 'success');
                event.target.value = '';
                await fetchImages();
            } catch (error) {
                console.error('Error uploading image:', error);
                showToast('Failed to upload image', 'error');
            }
        });

        // Download image
        async function downloadImage(imageId, filename) {
            try {
                const response = await fetch(`${API_URL}/images/${imageId}/download`);
                const blob = await response.blob();
                const url = window.URL.createObjectURL(blob);
                const a = document.createElement('a');
                a.href = url;
                a.download = filename;
                document.body.appendChild(a);
                a.click();
                a.remove();
                window.URL.revokeObjectURL(url);
                showToast('Image downloaded!', 'success');
            } catch (error) {
                console.error('Error downloading image:', error);
                showToast('Failed to download image', 'error');
            }
        }

        // Delete image
        async function deleteImage(imageId) {
            try {
                const response = await fetch(`${API_URL}/images/${imageId}`, {
                    method: 'DELETE'
                });
                
                if (!response.ok) {
                    throw new Error('Failed to delete image');
                }
                
                showToast('Image deleted', 'success');
                await fetchImages();
            } catch (error) {
                console.error('Error deleting image:', error);
                showToast('Failed to delete image', 'error');
            }
        }

        // Initial load
        fetchImages();
    </script>
</body>
</html>"
Observation: Create successful: /app/index.html
