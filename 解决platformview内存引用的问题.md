
一句话解决，在 ios_gl_render_target.mm 找到该方法替换


```
 IOSGLRenderTarget::~IOSGLRenderTarget() {
   FML_DCHECK(glGetError() == GL_NO_ERROR);
  //这里添加一句话--> 解决platform内存泄漏的问题
  [EAGLContext setCurrentContext:context_.get()];
   // Deletes on GL_NONEs are ignored
   glDeleteFramebuffers(1, &framebuffer_);
   glDeleteRenderbuffers(1, &colorbuffer_);
-
   FML_DCHECK(glGetError() == GL_NO_ERROR);
 }

```