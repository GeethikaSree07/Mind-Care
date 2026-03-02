# Quick Start Guide for Administrators

## Getting Started

### 1. Sign Up as Admin
Use the sign-up page and select "Admin / Counselor" as your role, or use the demo account:
- **Email**: admin@mindcare.com
- **Password**: admin123

### 2. Access Admin Panel
Navigate to the Admin Panel from the navigation menu (only visible to admin users).

## Populating Your Platform

### Creating Mental Health Resources

The platform includes sample resource templates in `/src/app/utils/sampleResources.ts` that you can use as inspiration. Here are some quick resources to create:

#### Stress Management Resources
1. **"5 Breathing Techniques for Instant Calm"**
   - Category: Stress Management
   - Tags: breathing, stress relief, anxiety, mindfulness
   - Content: Detailed breathing exercises (4-4-4-4 box breathing, 4-7-8 method, etc.)

2. **"Time Management for Busy Students"**
   - Category: Stress Management
   - Tags: time management, productivity, organization
   - Content: Pomodoro technique, task prioritization, calendar management

#### Anxiety Resources
3. **"Coping with Test Anxiety"**
   - Category: Anxiety
   - Tags: test anxiety, exam stress, study tips
   - Content: Before/during/after test strategies, breathing exercises

4. **"Grounding Techniques for Panic Attacks"**
   - Category: Anxiety
   - Tags: grounding, panic attacks, 5-4-3-2-1 technique
   - Content: 5-4-3-2-1 sensory exercise, progressive muscle relaxation

#### Depression Resources
5. **"Recognizing Signs of Depression"**
   - Category: Depression
   - Tags: depression, warning signs, mental health awareness
   - Content: Common symptoms, when to seek help, treatment options

#### Relationship Resources
6. **"Building Healthy Friendships in College"**
   - Category: Relationships
   - Tags: friendships, boundaries, communication
   - Content: Communication skills, setting boundaries, conflict resolution

#### Self-Care Resources
7. **"Daily Self-Care Routine"**
   - Category: Self-Care
   - Tags: self-care, wellness, routine, balance
   - Content: Morning/evening routines, four pillars of self-care

8. **"The Importance of Sleep"**
   - Category: Self-Care
   - Tags: sleep, sleep hygiene, rest, recovery
   - Content: Sleep hygiene tips, effects of sleep deprivation

### Managing Therapy Sessions

**Available Therapists:**
- Dr. Sarah Johnson - Anxiety & Depression
- Dr. Michael Chen - Stress Management
- Dr. Emily Rodriguez - Relationship Issues
- Dr. James Williams - Academic Stress

**Session Management:**
1. View all scheduled sessions in the Admin Panel → Sessions tab
2. Mark sessions as "Completed" or "Cancelled"
3. Add notes to sessions if needed
4. Monitor upcoming appointments

### Forum Moderation

**Best Practices:**
1. Review posts regularly for inappropriate content
2. Encourage supportive and respectful discussions
3. Remove posts that violate community guidelines
4. Respond to crisis-related posts with resources

**Community Guidelines:**
- Be respectful and supportive
- Maintain confidentiality
- No medical advice (encourage professional help)
- Report concerning content

### Tips for Success

1. **Start with Quality over Quantity**: Create 5-10 high-quality resources across different categories before expanding

2. **Update Regularly**: Keep resources current and relevant to student needs

3. **Monitor Engagement**: Check which resources are most viewed and create similar content

4. **Be Responsive**: Address student concerns and questions promptly

5. **Promote the Platform**: Share crisis resources prominently and encourage students to use the platform

### Important Reminders

⚠️ **Privacy**: This is a prototype. For production use, ensure HIPAA compliance and proper data security measures.

🆘 **Crisis Response**: Always display crisis hotlines prominently:
- National Suicide Prevention Lifeline: 988
- Crisis Text Line: Text HOME to 741741

💡 **Professional Support**: Encourage students to seek professional help for serious mental health concerns. The platform is a supplement, not a replacement for professional care.

## Need Help?

- Check the main README.md for technical documentation
- Review sample resources in `/src/app/utils/sampleResources.ts`
- Test all features with the student demo account (student@mindcare.com / student123)
