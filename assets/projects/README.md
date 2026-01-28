# Project Images

Place your project images in this folder.

## Image Guidelines

### Recommended Specifications

- **Format**: JPG, PNG, or WebP
- **Dimensions**: 800x600px (4:3 aspect ratio) or 1200x800px for higher quality
- **File Size**: < 500KB per image (optimize for web)
- **Quality**: 80-90% compression
- **Naming**: Use descriptive names (e.g., `object-detection-project.jpg`)

### Image Optimization Tools

1. **Online Tools**:
   - [TinyPNG](https://tinypng.com/) - PNG and JPG compression
   - [Squoosh](https://squoosh.app/) - Advanced image optimization
   - [ImageOptim](https://imageoptim.com/) - Mac application

2. **Command Line**:
   ```bash
   # Using ImageMagick
   convert input.jpg -resize 800x600 -quality 85 output.jpg
   ```

### Example File Structure

```
projects/
├── ai-chatbot.jpg
├── computer-vision-model.jpg
├── nlp-sentiment-analyzer.jpg
├── recommendation-system.jpg
├── medical-image-segmentation.jpg
└── gan-image-generator.jpg
```

### Fallback Behavior

If an image is not found, the portfolio will display a gradient background as a fallback. This is defined in the HTML using the `onerror` attribute:

```html
<img src="assets/projects/project1.jpg"
     alt="Project Description"
     onerror="this.style.background='linear-gradient(135deg, #667eea 0%, #764ba2 100%)'">
```

### Tips

- Use high-quality screenshots of your projects
- Include visualizations, dashboards, or results
- Ensure images represent your work accurately
- Consider adding before/after comparisons
- Use consistent styling across all images
- Add text overlays to highlight key metrics (optional)

### Image Sources

If you don't have project images yet, consider:
1. Screenshots from your actual projects
2. Architecture diagrams
3. Results visualizations (charts, graphs)
4. Dataset samples (if appropriate)
5. UI mockups or interfaces

### Accessibility

Always provide descriptive `alt` text for images in the HTML:

```html
<img src="assets/projects/your-project.jpg"
     alt="Real-time object detection system showing bounding boxes on street scene">
```
