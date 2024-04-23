# IO流和NIO流的操作示例

+ IO流的字节操作
```
File fin = new File("E:/elasticsearch.log");

        File fout = new File("E:/elasticsearch.txt");

        if (!fout.exists()) {
            fout.createNewFile();
        }

        InputStream in = new FileInputStream(fin);
        byte[] bytes = new byte[1024 * 1024 * 16];

        OutputStream out = new FileOutputStream(fout);

        int count;
        while ((count =in.read(bytes)) != -1) {
            out.write(bytes, 0, count);
        }

        out.flush();
        out.close();
        in.close();
```

+ NIO流的字节操作
```
File fileIn = new File("E:/elasticsearch.log");
        FileInputStream fin = new FileInputStream(fileIn);
        FileChannel finc = fin.getChannel();

        File fileOut = new File("E:/elasticsearch.txt");
        if (!fileOut.exists()) {
            fileOut.createNewFile();
        }
        FileOutputStream fout = new FileOutputStream(fileOut);
        FileChannel foutc = fout.getChannel();

        ByteBuffer buffer = ByteBuffer.allocateDirect(1024 * 1024 * 16);

//        int content;
        while (finc.read(buffer)!= -1) {
            buffer.flip();
            foutc.write(buffer);
            buffer.flip();
        }
        foutc.close();
        fout.close();
        finc.close();
        fin.close();
```