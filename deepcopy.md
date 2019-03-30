### 对象拷贝
```xml
<!-- 对象拷贝 -->
<dependency>
    <groupId>ma.glasnost.orika</groupId>
    <artifactId>orika-core</artifactId>
    <version>1.4.6</version>
</dependency>

```

### JAVA深度复制
```java
package com.ufgov.is.client.util;
import java.beans.BeanInfo;
import java.beans.Introspector;
import java.beans.MethodDescriptor;
import java.io.ByteArrayInputStream;
import java.io.ByteArrayOutputStream;
import java.io.File;
import java.io.FileInputStream;
import java.io.IOException;
import java.io.InputStream;
import java.io.ObjectInputStream;
import java.io.ObjectOutputStream;
import java.io.OutputStream;
import java.lang.reflect.Method;
import com.ufgov.is.share.util.Base64;
/**
 * @ClassName: ClientObjectUtil
 * @Description: 对象处理工具类
 * @author lirui
 * @date 2017年7月4日 上午9:42:22
 */
public class ClientObjectUtil {
  public static Object base64StringToObject(String base64) {
    byte[] data = Base64.decode(base64.getBytes());
    return bytesToObject(data);
  }
  public static String objectToBase64String(Object object) {
    byte[] data = objectToBytes(object);
    return new String(Base64.encode(data));
  }
  public static byte[] objectToBytes(Object object) {
    byte[] data = null;
    try {
      if (object != null) {
        ByteArrayOutputStream bos = new ByteArrayOutputStream();
        ObjectOutputStream oos;
        oos = new ObjectOutputStream(bos);
        oos.writeObject(object);
        oos.flush();
        data = bos.toByteArray();
        oos.close();
        bos.close();
      }
    } catch (IOException e) {
      throw new RuntimeException(e.getMessage(), e);
    }
    return data;
  }
  /**
   *
   * @param bytes
   *            用objectToBytes生成的字节
   * @return
   */
  public static Object bytesToObject(byte[] bytes) {
    Object object = null;
    try {
      ByteArrayInputStream bis = new ByteArrayInputStream(bytes);
      ObjectInputStream ois = new ObjectInputStream(bis);
      object = ois.readObject();
      ois.close();
      bis.close();
    } catch (IOException e) {
      throw new RuntimeException(e.getMessage(), e);
    } catch (ClassNotFoundException e) {
      throw new RuntimeException(e.getMessage(), e);
    }
    return object;
  }
  public static Object deepCopy(Object object) {
    return bytesToObject(objectToBytes(object));
  }
  public static byte[] getBytesFromFile(File f) throws IOException {
    FileInputStream fo = null;
    try {
      fo = new FileInputStream(f);
      return inputStreamToBytes(fo);
    } finally {
      fo.close();
    }
  }
  public static byte[] inputStreamToBytes(InputStream in) throws IOException {
    byte[] buffer = new byte[255];
    ByteArrayOutputStream out = new ByteArrayOutputStream();
    int offset = 0;
    while ((offset = in.read(buffer)) >= 0) {
      out.write(buffer, 0, offset);
    }
    return out.toByteArray();
  }
  public static void writeObject(Object source, OutputStream output) throws IOException {
    if (source != null) {
      ObjectOutputStream objectOutput = new ObjectOutputStream(output);
      objectOutput.writeObject(source);
      objectOutput.flush();
      objectOutput.close();
      output.close();
    }
  }
  public static Object readObject(InputStream input) throws IOException, ClassNotFoundException {
    ObjectInputStream objectInput = new ObjectInputStream(input);
    Object object = objectInput.readObject();
    objectInput.close();
    input.close();
    return object;
  }
  public static Object invokeMethod(Object source, String method, Object[] params) {
    Method m = null;
    try {
      BeanInfo info = Introspector.getBeanInfo(source.getClass());
      MethodDescriptor[] methods = info.getMethodDescriptors();
      MethodDescriptor methodDesc = null;
      for (int i = 0; i < methods.length; i++) {
        methodDesc = methods[i];
        if (methodDesc.getName().equals(method)) {
          m = methodDesc.getMethod();
          break;
        }
      }
      if (m != null) {
        return m.invoke(source, params);
      } else {
        return null;
      }
    } catch (Exception ex) {
      throw new RuntimeException(ex);
    }
  }
}

```
