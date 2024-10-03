
```
Responsive media query template
Desktop first 
    
    /* Base container */
    .container {
      max-width: 1536px;
      margin-inline: auto;
      padding-inline: 0.5px;
    }
    
    /* Large desktops (max-width: 1536px) */
    @media (max-width: 1536px) {
      .container {
        min-width: 1280px;
      }
    }
    
    /* Desktops (max-width: 1280px) */
    @media (max-width: 1280px) {
      .container {
        min-width: 1024px;
      }
    }
    
    /* Small laptops (max-width: 1024px) */
    @media (max-width: 1024px) {
      .container {
        min-width: 768px;
      }
    }
    
    /* Tablets (max-width: 768px) */
    @media (max-width: 768px) {
      .container {
        min-width: 640px;
      }
    }
    
    /* Large phones (max-width: 640px) */
    @media (max-width: 640px) {
      .container {
        min-width: 475px;
      }
    }
    
    /* Small phones (max-width: 475px) */
    @media (max-width: 475px) {
      .container {
        min-width: 100%;
      }
    }
```