# Alpine.js + Fuse.js Search Demo

A simple client-side search application that demonstrates how to combine Alpine.js for reactive UI and Fuse.js for fuzzy search functionality.

## Technologies Used

- **[Alpine.js](https://alpinejs.dev/)** - Lightweight JavaScript framework for reactive UI
- **[Fuse.js](https://fusejs.io/)** - Powerful fuzzy search library
- **Vanilla CSS** - Custom styling with modern design patterns
- **JSON** - Data storage format

## How It Works

### 1. Data Structure
Each person record contains:
```json
{
  "id": 1,
  "name": "Alice Johnson",
  "role": "developer",
  "motto": "Better is better"
}
```

### 2. Alpine.js Component
The main component (`searchApp()`) handles:
- **Data Loading**: Fetches `people.json` on page load
- **Search State**: Manages search term and filtered results
- **Fuse.js Integration**: Initializes fuzzy search with configuration
- **Reactive Updates**: Automatically updates UI when search term changes

### 3. Fuse.js Configuration
```javascript
this.fuse = new Fuse(this.people, {
    keys: ['name', 'role', 'motto'],    // Searchable fields
    threshold: 0.3,                     // Match sensitivity (0 = exact, 1 = match anything)
    includeScore: true,                 // Include match scores
    includeMatches: true                // Include match details
});
```

### 4. Search Process
1. User types in search input
2. Alpine.js detects input change (`@input="performSearch()"`)
3. Fuse.js performs fuzzy search across name, role, and motto fields
4. Results are filtered and displayed in real-time
5. UI shows result count and handles empty states


## Getting Started

1. Clone or download the project files
2. Start a local web server (required for loading JSON data due to CORS restrictions):

   Python 3:
   ```bash
   python -m http.server 8000
   ```

3. Open your browser and navigate to `http://localhost:8000/search.html`
4. Start searching by typing in the search box.

## Customization

### Adding More Data
Edit `people.json` to add more people records or change the fields:
```json
{
  "id": 101,
  "name": "Your Name",
  "role": "your-role",
  "motto": "Your inspiring motto",
  "skills": "List of skills"
}
```

### Modifying Search Fields
Update the Fuse.js configuration in `index.html`:
```javascript
keys: ['name', 'role', 'motto', 'department', 'skills']  // Add more fields
```

### Adjusting Search Sensitivity
Modify the `threshold` value in Fuse.js configuration:
- `0.0` = Exact matches only
- `0.3` = Balanced (default)
- `0.6` = More lenient matching
- `1.0` = Match anything

## Django Integration

This example can be easily adapted for use in a Django project. Here's how to modify it for API-based data fetching:

### 1. Django Backend Setup

Create a basic templates view to render the search page:

```python
# views.py
from django.shortcuts import render

def search(request):
    return render(request, 'search.html')
```

Using Django REST Framework, we can create a serializer for the Person model and use it to serialize the data, then return the serialized data as a JSON response with an API view:

```python
# serializers.py (if using Django REST Framework)
from rest_framework import serializers
from .models import Person

class PersonSerializer(serializers.ModelSerializer):
    class Meta:
        model = Person
        fields = ['id', 'name', 'role', 'motto']

# views.py with DRF
from rest_framework.decorators import api_view
from rest_framework.response import Response
from .models import Person
from .serializers import PersonSerializer

@api_view(['GET'])
def people_api(request):
    people = Person.objects.all()
    serializer = PersonSerializer(people, many=True)
    return Response(serializer.data)
```
*Also, see Django-ninja for an newer alternative package for building APIs.*

URL configuration:

```python
# urls.py
from django.urls import path
from . import views

urlpatterns = [
    path('', views.search, name='search'),
    path('api/people/', views.people_api, name='people_api'),
]
```

### 2. Frontend Modifications

Update the Alpine.js component to fetch the data from the Django API endpoint:

```javascript
// In search.html, modify the init() function
async init() {
    try {
        // Change from local file to Django API endpoint
        const response = await fetch('/api/people/');
        this.people = await response.json();
        
        // Initialize Fuse.js with search configuration
        this.fuse = new Fuse(this.people, {
            keys: ['name', 'role', 'motto'],
            threshold: 0.3,
            includeScore: true,
            includeMatches: true
        });
        
        this.loading = false;
    } catch (error) {
        console.error('Error loading data:', error);
        this.loading = false;
    }
}
```


### 3. Template Integration

Either use the search.html file as is, or create a Django template which includes the content from the body of search.html and imports alpine.js and fuse.js.

### 4. Further Improvement

Why not take a hybrid approach and add search filtering on the backend? Present users with a series of dropdowns to filter the results on the backend, then perform the fuzzy search on the frontend. `django-filter` is a great package for this.
