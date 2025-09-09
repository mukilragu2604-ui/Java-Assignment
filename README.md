import java.util.*;

// Enum for post status
enum PostStatus {
    DRAFT, REVIEW, PUBLISHED
}

// Base Author class
class Author {
    protected String authorId;
    protected String name;
    protected String email;
    protected String bio;
    protected String role;

    public Author(String authorId, String name, String email, String bio, String role) {
        this.authorId = authorId;
        this.name = name;
        this.email = email;
        this.bio = bio;
        this.role = role;
    }

    public String getAuthorId() {
        return authorId;
    }

    public String getName() {
        return name;
    }

    public String getRole() {
        return role;
    }

    public void publish(Post post) {
        // Default publish policy
        if (post.getStatus() == PostStatus.REVIEW) {
            post.setStatus(PostStatus.PUBLISHED);
            System.out.println("Post '" + post.getTitle() + "' published by " + name);
        } else {
            System.out.println("Cannot publish post '" + post.getTitle() + "' unless it is under REVIEW.");
        }
    }
}

// StaffWriter inherits Author
class StaffWriter extends Author {
    public StaffWriter(String authorId, String name, String email, String bio) {
        super(authorId, name, email, bio, "StaffWriter");
    }

    @Override
    public void publish(Post post) {
        // StaffWriter can publish directly from DRAFT
        if (post.getStatus() == PostStatus.DRAFT || post.getStatus() == PostStatus.REVIEW) {
            post.setStatus(PostStatus.PUBLISHED);
            System.out.println("StaffWriter '" + name + "' published post '" + post.getTitle() + "'");
        } else {
            System.out.println("Cannot publish post '" + post.getTitle() + "'");
        }
    }
}

// GuestAuthor inherits Author
class GuestAuthor extends Author {
    public GuestAuthor(String authorId, String name, String email, String bio) {
        super(authorId, name, email, bio, "GuestAuthor");
    }

    @Override
    public void publish(Post post) {
        // GuestAuthor can publish only from REVIEW
        if (post.getStatus() == PostStatus.REVIEW) {
            post.setStatus(PostStatus.PUBLISHED);
            System.out.println("GuestAuthor '" + name + "' published post '" + post.getTitle() + "'");
        } else {
            System.out.println("GuestAuthor cannot publish post unless it's under REVIEW.");
        }
    }
}

// Post class
class Post {
    private String postId;
    private String title;
    private String content;
    private PostStatus status;
    private List<String> tags;
    private Category category;
    private Author author;

    public Post(String postId, String title, String content, Author author) {
        this.postId = postId;
        this.title = title;
        this.content = content;
        this.status = PostStatus.DRAFT;
        this.tags = new ArrayList<>();
        this.author = author;
    }

    // Getters and Setters
    public String getPostId() {
        return postId;
    }

    public String getTitle() {
        return title;
    }

    public PostStatus getStatus() {
        return status;
    }

    public void setStatus(PostStatus status) {
        this.status = status;
    }

    public List<String> getTags() {
        return tags;
    }

    public void addTag(String tag) {
        tags.add(tag);
    }

    public Category getCategory() {
        return category;
    }

    public void setCategory(Category category) {
        this.category = category;
    }

    public Author getAuthor() {
        return author;
    }

    public void setContent(String content) {
        this.content = content;
    }

    public String getContent() {
        return content;
    }
}

// Category class
class Category {
    private String categoryId;
    private String name;
    private String description;
    private Category parent;

    public Category(String categoryId, String name, String description, Category parent) {
        this.categoryId = categoryId;
        this.name = name;
        this.description = description;
        this.parent = parent;
    }

    public String getName() {
        return name;
    }

    public Category getParent() {
        return parent;
    }
}

// CMSService class
class CMSService {
    private Map<String, Author> authors = new HashMap<>();
    private Map<String, Category> categories = new HashMap<>();
    private Map<String, Post> posts = new HashMap<>();

    // Add author
    public void addAuthor(Author author) {
        authors.put(author.getAuthorId(), author);
        System.out.println("Added author: " + author.getName());
    }

    // Add category
    public void addCategory(Category category) {
        categories.put(category.getName(), category);
        System.out.println("Added category: " + category.getName());
    }

    // Create post
    public Post createPost(String postId, String title, String content, String authorId) {
        Author author = authors.get(authorId);
        if (author == null) {
            System.out.println("Author not found!");
            return null;
        }
        Post post = new Post(postId, title, content, author);
        posts.put(postId, post);
        System.out.println("Post created: " + title);
        return post;
    }

    // Edit post content
    public void editPost(String postId, String newContent) {
        Post post = posts.get(postId);
        if (post != null) {
            post.setContent(newContent);
            System.out.println("Post updated: " + post.getTitle());
        }
    }

    // Categorize post
    public void categorizePost(String postId, String categoryName) {
        Post post = posts.get(postId);
        Category category = categories.get(categoryName);
        if (post != null && category != null) {
            post.setCategory(category);
            System.out.println("Post '" + post.getTitle() + "' categorized under " + categoryName);
        }
    }

    // Submit for review
    public void submitForReview(String postId) {
        Post post = posts.get(postId);
        if (post != null && post.getStatus() == PostStatus.DRAFT) {
            post.setStatus(PostStatus.REVIEW);
            System.out.println("Post '" + post.getTitle() + "' submitted for review.");
        } else {
            System.out.println("Cannot submit post for review.");
        }
    }

    // Publish post using author's policy
    public void publishPost(String postId) {
        Post post = posts.get(postId);
        if (post != null) {
            post.getAuthor().publish(post);
        }
    }

    // List posts by category
    public void listByCategory(String categoryName) {
        System.out.println("Posts under category: " + categoryName);
        for (Post post : posts.values()) {
            if (post.getCategory() != null && post.getCategory().getName().equals(categoryName)) {
                System.out.println("- " + post.getTitle() + " [" + post.getStatus() + "]");
            }
        }
    }

    // Analytics: count by author
    public void printAuthorAnalytics() {
        Map<String, Integer> countMap = new HashMap<>();
        for (Post post : posts.values()) {
            String name = post.getAuthor().getName();
            countMap.put(name, countMap.getOrDefault(name, 0) + 1);
        }
        System.out.println("Author Publication Counts:");
        for (String authorName : countMap.keySet()) {
            System.out.println(authorName + ": " + countMap.get(authorName));
        }
    }

    // Overloaded search methods
    public void search(String title) {
        System.out.println("Searching by title: " + title);
        for (Post post : posts.values()) {
            if (post.getTitle().contains(title)) {
                System.out.println("- " + post.getTitle());
            }
        }
    }

    public void searchByTag(String tag) {
        System.out.println("Searching by tag: " + tag);
        for (Post post : posts.values()) {
            if (post.getTags().contains(tag)) {
                System.out.println("- " + post.getTitle());
            }
        }
    }

    public void searchByDateRange(Date from, Date to) {
        // For demonstration, this is a placeholder
        System.out.println("Searching by date range not implemented.");
    }
}

// Main class to test the system
public class CMSAppMain {
    public static void main(String[] args) {
        CMSService service = new CMSService();

        // Create authors
        Author staff = new StaffWriter("A001", "Alice", "alice@example.com", "Tech writer");
        Author guest = new GuestAuthor("A002", "Bob", "bob@example.com", "Guest blogger");

        service.addAuthor(staff);
        service.addAuthor(guest);

        // Create categories
        Category tech = new Category("C001", "Technology", "Tech-related posts", null);
        Category health = new Category("C002", "Health", "Health and wellness", null);

        service.addCategory(tech);
        service.addCategory(health);

        // Create posts
        Post post1 = service.createPost("P001", "AI Trends 2025", "Content about AI.", "A001");
        Post post2 = service.createPost("P002", "Healthy Living", "Content about health.", "A002");

        // Edit posts
        service.editPost("P001", "Updated content about AI trends.");

        // Add tags
        post1.addTag("AI");
        post1.addTag("Trends");
        post2.addTag("Health");

        // Categorize posts
        service.categorizePost("P001", "Technology");
        service.categorizePost("P002", "Health");

        // Submit for review
        service.submitForReview("P001");
        service.submitForReview("P002");

        // Publish posts
        service.publishPost("P001"); // StaffWriter can publish from DRAFT/REVIEW
        service.publishPost("P002"); // GuestAuthor can only publish from REVIEW

        // List posts by category
        service.listByCategory("Technology");
        service.listByCategory("Health");

        // Print analytics
        service.printAuthorAnalytics();

        // Search by title and tag
        service.search("AI");
        service.searchByTag("Health");
    }
}
