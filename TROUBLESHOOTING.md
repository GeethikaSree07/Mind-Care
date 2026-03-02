# Troubleshooting Guide

## Common Issues and Solutions

### Authentication Issues

#### "Failed to sign in" or "Invalid credentials"
**Solution:**
- Verify you're using the correct email and password
- Try using the demo accounts:
  - Admin: admin@mindcare.com / admin123
  - Student: student@mindcare.com / student123
- Clear your browser cache and try again
- Check if you created an account with a different email

#### "Unauthorized" errors when accessing pages
**Solution:**
- Make sure you're logged in
- Your session may have expired - try logging out and back in
- Some pages (like Admin Panel) require admin role

### Resource Issues

#### Resources not loading
**Solution:**
- Check your internet connection
- Refresh the page
- If you're an admin, make sure you've created some resources first
- Check browser console for error messages

#### Can't create/edit resources (Admin)
**Solution:**
- Ensure you're logged in as an admin user
- Check that all required fields are filled in
- Verify your session hasn't expired

### Therapy Session Issues

#### Sessions not appearing
**Solution:**
- Refresh the page
- As a student, you'll only see your own sessions
- As an admin, you should see all sessions
- Make sure sessions were created successfully

#### Can't schedule a session
**Solution:**
- Check that you've selected a date, time, and therapist
- Ensure the date is in the future
- Verify you're logged in

### Forum Issues

#### Posts not showing up
**Solution:**
- Refresh the page
- Check if filters are applied (category selection)
- Clear search query if active

#### Can't create a post
**Solution:**
- Ensure you're logged in
- Fill in all required fields (title, content, category)
- Check your internet connection

#### Replies not appearing
**Solution:**
- Refresh the page
- Make sure you clicked "Post Reply" button
- Check that content field wasn't empty

### Admin Panel Issues

#### Can't access Admin Panel
**Solution:**
- Verify you signed up with role "Admin / Counselor"
- Or use the demo admin account: admin@mindcare.com / admin123
- Students cannot access the Admin Panel

#### Stats not updating
**Solution:**
- Refresh the page
- Create some content first (resources, sessions, posts)
- Stats update when data is fetched

### General Issues

#### Page not found (404)
**Solution:**
- Check the URL is correct
- Navigate using the menu instead of typing URLs
- Return to home page and try again

#### Slow loading
**Solution:**
- Check your internet connection
- The first load may take longer (backend cold start)
- Subsequent loads should be faster

#### Blank page or white screen
**Solution:**
- Check browser console for errors (F12 or right-click → Inspect)
- Try a different browser
- Clear browser cache
- Disable browser extensions that might interfere

## Developer Troubleshooting

### Backend Issues

#### 500 Internal Server Error
**Check:**
- Server logs in Supabase dashboard
- Environment variables are set correctly
- KV store is accessible
- Supabase service is running

#### CORS errors
**Check:**
- CORS configuration in server/index.tsx
- Request headers include Authorization
- Origin is allowed

### Frontend Issues

#### Component not rendering
**Check:**
- Import statements are correct
- Component is exported properly
- No TypeScript errors
- Props are passed correctly

#### State not updating
**Check:**
- AuthContext is wrapped around components
- useState/useEffect hooks are used correctly
- API calls are returning data
- Error handling is in place

## Getting Help

If you continue experiencing issues:

1. **Check the Console**: Open browser developer tools (F12) and look for error messages
2. **Review Code**: Check the relevant component or API route
3. **Test with Demo Accounts**: Use demo accounts to rule out account-specific issues
4. **Simplify**: Try the minimal working example to isolate the issue

## Reporting Bugs

When reporting issues, please include:
- What you were trying to do
- What happened instead
- Any error messages from the console
- Steps to reproduce the issue
- Browser and version you're using
