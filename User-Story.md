### User Story: Accessing QA Resources Hub

As a QA professional, I want to access a curated collection of QA resources so that I can find tools and materials to improve my testing processes.

**Description:**
The QA Resources Hub page provides a comprehensive collection of resources including articles, templates, checklists, videos, and tools. Users can search, filter, and access these resources to enhance their QA knowledge and practices.

**Acceptance Criteria:**

1. **Header Section:**
   - The page should have a visually appealing header with a gradient background.
   - The header should display the title "QA Resources Hub" and a subtitle "Curated collection of testing tools and materials".

2. **Search and Filter:**
   - Users should be able to search for resources using a search bar.
   - Users should be able to filter resources by type (e.g., Article, Template, Checklist, Video, Tool).
   - The search bar should have a clear button to reset the search term.
   - The filter buttons should display the count of resources for each type.

3. **Resource Listing:**
   - Resources should be displayed in a responsive grid layout.
   - Each resource should be represented by a card that includes:
     - An icon representing the resource type.
     - The resource title.
     - A brief description.
     - Tags associated with the resource.
     - A button to access the resource.
   - The cards should have hover effects for better user interaction.

4. **Loading and Error States:**
   - While resources are being fetched, skeleton loaders should be displayed.
   - If there is an error fetching resources, an error message should be displayed with a retry button.

5. **Infinite Scrolling:**
   - The page should support infinite scrolling to load more resources as the user scrolls down.

6. **Accessibility:**
   - The page should be accessible, with proper ARIA labels and roles.
   - The search bar and filter buttons should be keyboard navigable.

7. **Footer:**
   - The page should have a footer with relevant links and information.

**Tasks:**
1. Design the header section with a gradient background and text.
2. Implement the search bar with a clear button.
3. Implement filter buttons with resource counts.
4. Fetch and display resources in a grid layout.
5. Implement skeleton loaders for the loading state.
6. Implement error handling with a retry button.
7. Add infinite scrolling functionality.
8. Ensure the page is accessible with proper ARIA labels and roles.
9. Design and implement the footer section.

**Notes:**
- Ensure the page is responsive and works well on different screen sizes.
- Use appropriate animations and transitions for a smooth user experience.
- Follow best practices for accessibility and performance.