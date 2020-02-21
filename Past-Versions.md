# midiAudioPlayer.java (Dec 4, 2019)

```
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.io.File;
import java.io.FileNotFoundException;
import java.io.IOException;

import javax.sound.midi.InvalidMidiDataException;
import javax.sound.midi.MidiSystem;
import javax.sound.midi.MidiUnavailableException;
import javax.sound.midi.Sequence;
import javax.sound.midi.Sequencer;
import javax.sound.sampled.AudioSystem;
import javax.sound.sampled.Clip;
import javax.sound.sampled.LineUnavailableException;
import javax.sound.sampled.UnsupportedAudioFileException;
import javax.swing.Timer;

public class midiAudioPlayer {
	private File file;
	private Sequencer sequencer;
	private Sequence sequence;
	private String status;
	private long currentTick;
	private boolean looping;

	public midiAudioPlayer(File f) {
		status = "stopped";
		file = f;
		try {
			sequencer = MidiSystem.getSequencer();
			sequencer.open();
			sequence = MidiSystem.getSequence(file);
			sequencer.setSequence(sequence);
		} catch (MidiUnavailableException e) {
			errorWindow error = new errorWindow(e, "007");
			e.printStackTrace();
		} catch (InvalidMidiDataException e) {
			errorWindow error = new errorWindow(e, "008");
			e.printStackTrace();
		} catch (IOException e) {
			errorWindow error = new errorWindow(e, "009");
			e.printStackTrace();
		}
	}
	public long length() {
		return sequencer.getTickLength();
	}
	public long current() {
		long frame = 0;
		if (sequencer.getTickPosition() > sequencer.getTickLength()) {
			frame = Math.abs((sequencer.getTickLength() * (sequencer.getTickPosition() / sequencer.getTickLength()))
					- sequencer.getTickPosition());
		} else {
			frame = sequencer.getTickPosition();
		}
		return frame;
	}
	public int currentSec() {
		long current = sequencer.getMicrosecondPosition();
		if (current > sequencer.getMicrosecondLength()) {
			current -= sequencer.getMicrosecondLength();
		}
		if (sequencer.getMicrosecondPosition() == sequencer.getMicrosecondLength()) {
			status = "stopped";
		}
		// System.out.println(current);
		int second = (int) (current * Math.pow(10, -6));
		// System.out.println(second);
		return second;
	}
	public int lengthSec() {
		long length = sequencer.getMicrosecondLength();
		int secondLength = (int) (length * Math.pow(10, -6));
		// System.out.println(secondLength);
		return secondLength;
	}
	public String timeFormatted() {
		String formatted = "";
		int second = currentSec();
		int minute = 0;
		if (second > 60) {
			minute = second / 60;
			second -= 60 * (second / 60);
		}
		if (second < 10) {
			formatted += ("" + minute + ":0" + second);
		} else {
			formatted += ("" + minute + ":" + second);
		}
		formatted += " / ";
		second = lengthSec();
		minute = 0;
		if (second > 60) {
			minute = second / 60;
			second -= 60 * (second / 60);
		}
		if (second < 10) {
			formatted += ("" + minute + ":0" + second);
		} else {
			formatted += ("" + minute + ":" + second);
		}
		return formatted;
	}
	public void resetMidiStream() {
		try {
			sequencer = MidiSystem.getSequencer();
			sequencer.open();
			sequence = MidiSystem.getSequence(file);
			sequencer.setSequence(sequence);
		} catch (MidiUnavailableException e) {
			errorWindow error = new errorWindow(e, "007");
			e.printStackTrace();
		} catch (InvalidMidiDataException e) {
			errorWindow error = new errorWindow(e, "008");
			e.printStackTrace();
		} catch (IOException e) {
			errorWindow error = new errorWindow(e, "009");
			e.printStackTrace();
		}
	}
	public void play() {
		if (status.equals("stopped")) {
			jump((long) 0);
			sequencer.start();
			status = "playing";
		} else if (status.equals("paused")) {
			sequencer.start();
			status = "playing";
		} else if (status.equals("loop toggled")) {
			sequencer.start();
			status = "playing";
		}
	}
	public void pause() {
		if (status.equals("playing")) {
			this.currentTick = this.sequencer.getMicrosecondPosition();
			this.sequencer.stop();
			status = "paused";
		}
	}
	public void resumeAudio() {
		if (!status.equals("playing")) {
			resetMidiStream();
			sequencer.setMicrosecondPosition(currentTick);
			this.play();
		}
	}
	public void restart() {
		sequencer.stop();
		resetMidiStream();
		currentTick = 0L; // umm
		sequencer.setMicrosecondPosition(0);
		this.play();
	}
	public void stop() {
		currentTick = 0L;
		sequencer.stop();
		status = "stopped";
	}
	public void jump(long c) {
		if (c >= 0 && c < sequencer.getMicrosecondLength()) {
			sequencer.stop();
			resetMidiStream();
			currentTick = c;
			sequencer.setMicrosecondPosition(c);
			status = ("loop toggled");
			play();
		}
	}
	public void loop() {
		sequencer.setLoopCount(Sequencer.LOOP_CONTINUOUSLY);
	}
	public long length1() {
		return sequencer.getMicrosecondLength();
	}
	public void stopLoop() {
		sequencer.setLoopCount(new Integer(0));
	}
}
```
***
# MidiGUI.java (Dec 20, 2019)

```
import java.awt.Color;
import java.awt.Dimension;
import java.awt.GridBagLayout;
import java.awt.GridLayout;
import java.awt.Image;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.awt.event.MouseEvent;
import java.awt.event.MouseListener;
import java.io.File;
import java.io.IOException;
import java.net.MalformedURLException;
import java.net.URL;

import javax.imageio.ImageIO;
import javax.swing.BorderFactory;
import javax.swing.ImageIcon;
import javax.swing.JButton;
import javax.swing.JFileChooser;
import javax.swing.JFrame;
import javax.swing.JLabel;
import javax.swing.JMenu;
import javax.swing.JMenuBar;
import javax.swing.JMenuItem;
import javax.swing.JPanel;
import javax.swing.JSlider;
import javax.swing.Timer;
import javax.swing.filechooser.FileNameExtensionFilter;

public class MidiGUI {

	private boolean stopped;
	private boolean loopState;

	private midiAudioPlayer midi;

	private File file;
	private String fileName;

	private Dimension dim;

	public MidiGUI(Dimension d, File f) {
		dim = d;
		file = f;
		stopped = true;
		loopState = false;
		fileName = file.getName();
	}

	public void show() {
		stopped = true;
		JFrame frame = new JFrame(fileName + " - Midi Player");
		frame.setResizable(false);
		frame.setSize(400, 200);

		frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

		JPanel controls = new JPanel(new GridLayout(0, 4));
		JPanel slide = new JPanel(new GridLayout(0, 2, 5, 5));
		JPanel text = new JPanel(new GridLayout(0,1,5,5));
		text.setLayout(new GridBagLayout());
		

		midi = new midiAudioPlayer(file.getAbsoluteFile());
		JButton play = new JButton("Play");
		Image playimg = null;
		try {
			playimg = ImageIO.read(new URL("https://bitterli.us/java/audio/Play.gif").openStream());
			play.setText("");
		} catch (MalformedURLException e1) {
			errorWindow window = new errorWindow(e1, "005");
			window.show();
			e1.printStackTrace();
		} catch (IOException e1) {
			errorWindow window = new errorWindow(e1, "006");
			window.show();
			e1.printStackTrace();
		}
		play.setIcon(new ImageIcon(playimg));

		JButton pause = new JButton("Pause");
		Image pauseimg = null;
		try {
			pauseimg = ImageIO.read(new URL("https://bitterli.us/java/audio/Pause.png").openStream());
			pause.setText("");
		} catch (MalformedURLException e1) {
			errorWindow window = new errorWindow(e1, "005");
			window.show();
			e1.printStackTrace();
		} catch (IOException e1) {
			errorWindow window = new errorWindow(e1, "006");
			window.show();
			e1.printStackTrace();
		}
		pause.setIcon(new ImageIcon(pauseimg));

		JButton stop = new JButton("Stop");
		Image stopimg = null;
		try {
			stopimg = ImageIO.read(new URL("https://bitterli.us/java/audio/Stop.gif").openStream());
			stop.setText("");
		} catch (MalformedURLException e1) {
			errorWindow window = new errorWindow(e1, "005");
			window.show();
			e1.printStackTrace();
		} catch (IOException e1) {
			errorWindow window = new errorWindow(e1, "006");
			window.show();
			e1.printStackTrace();
		}
		stop.setIcon(new ImageIcon(stopimg));

		JButton loop = new JButton("Loop");
		Image loopimg = null;
		try {
			loopimg = ImageIO.read(new URL("https://bitterli.us/java/audio/Loop.png").openStream());
			loop.setText("");
		} catch (MalformedURLException e1) {
			errorWindow window = new errorWindow(e1, "005");
			window.show();
			e1.printStackTrace();
		} catch (IOException e1) {
			errorWindow window = new errorWindow(e1, "006");
			window.show();
			e1.printStackTrace();
		}
		loopimg = loopimg.getScaledInstance(15, 15, 0);
		loop.setIcon(new ImageIcon(loopimg));

		JLabel time = new JLabel(midi.currentSec() + " / " + midi.lengthSec());

		play.setPreferredSize(new Dimension(40, 40));
		play.setBackground(Color.LIGHT_GRAY);

		pause.setPreferredSize(new Dimension(40, 40));
		pause.setBackground(Color.LIGHT_GRAY);

		stop.setPreferredSize(new Dimension(40, 40));
		stop.setBackground(Color.LIGHT_GRAY);

		loop.setPreferredSize(new Dimension(40, 40));
		loop.setBackground(Color.LIGHT_GRAY);

		JSlider slider = new JSlider(0, 100, 0);
		slider.setPaintLabels(true);

		slider.setPreferredSize(new Dimension(40, 40));

		play.addActionListener(new ActionListener() {

			public void actionPerformed(ActionEvent e) {
				midi.play();
				stopped = false;
			}

		});

		pause.addActionListener(new ActionListener() {

			public void actionPerformed(ActionEvent e) {
				midi.pause();
			}
		});

		stop.addActionListener(new ActionListener() {

			public void actionPerformed(ActionEvent e) {
				midi.stop();
				stopped = true;
			}
		});

		loop.addActionListener(new ActionListener() {

			public void actionPerformed(ActionEvent e) {
				if (!loopState && !stopped) {
					loop.setBackground(Color.GRAY);
					loopState = true;
					midi.loop();
				} else if (!stopped) {
					loop.setBackground(Color.LIGHT_GRAY);
					loopState = false;
					midi.stopLoop();
				} else if (!loopState) {
					midi.play();
					loop.setBackground(Color.GRAY);
					loopState = true;
					midi.loop();
					stopped = false;
				} else {
					midi.play();
					loop.setBackground(Color.LIGHT_GRAY);
					loopState = false;
					midi.stopLoop();
					stopped = false;
				}
			}
		});

		ActionListener taskPerformed = new ActionListener() {
			public void actionPerformed(ActionEvent e) {
				// sets the slider
				int getSliderValue = (int) (((double) midi.current() / (double) midi.length()) * 100);
				slider.setValue(getSliderValue);

				// sets the JLabel
				time.setText(midi.timeFormatted());
			}
		};
		Timer t = new Timer(100, taskPerformed);
		t.start();

		slider.addMouseListener(new MouseListener() {

			@Override
			public void mouseClicked(MouseEvent e) {
				int mousePos = e.getX() / 2;
				long s = ((midi.length1() * mousePos / 100));
				midi.jump(s);
			}

			@Override
			public void mouseEntered(MouseEvent e) {
			}

			@Override
			public void mouseExited(MouseEvent e) {
			}

			@Override
			public void mousePressed(MouseEvent e) {
			}

			@Override
			public void mouseReleased(MouseEvent e) {
			}

		});

		JMenuBar main = new JMenuBar();
		WrapLayout layout = new WrapLayout(WrapLayout.LEFT, 0, 0);
		main.setLayout(layout);
		JMenu fileMenu = new JMenu("File");
		JMenuItem open = new JMenuItem("Open");
		open.addActionListener(new ActionListener() {

			@Override
			public void actionPerformed(ActionEvent arg0) {
				getFile();
				if (fileType().equals("wav") || fileType().equals("aif") || fileType().equals(".au")) {
					midi.stop();
					SampleGUI sam = new SampleGUI(dim, file);
					sam.show();
					frame.dispose();
				} else if (fileType().equals("mp4")) {
					midi.stop();
					VideoGUI vid = new VideoGUI(dim, file);
					vid.show();
					frame.dispose();
				} else {
					midi.stop();
					midi = new midiAudioPlayer(file.getAbsoluteFile());

					if (loopState) {
						loop.setBackground(Color.LIGHT_GRAY);
						loopState = false;
					}
				}
			}

			private void getFile() {
				JFileChooser j = new JFileChooser();
				j.setFileFilter(new FileNameExtensionFilter("Media Files", "wav", "au", "aif", "mid", "mp4"));
				j.showOpenDialog(null);
				file = j.getSelectedFile();
			}

			private String fileType() {
				String fileName = file.getName();
				String fileType = "";
				for (int i = fileName.length() - 3; i < fileName.length(); i++) {
					fileType += fileName.substring(i, i + 1);
				}
				return fileType;
			}
		});
		fileMenu.add(open);

		JMenuItem close = new JMenuItem("Close");
		close.addActionListener(new ActionListener() {

			@Override
			public void actionPerformed(ActionEvent e) {
				frame.dispose();
			}

		});
		fileMenu.add(close);

		main.add(fileMenu);

		JMenu helpMenu = new JMenu("Help");

		JMenuItem about = new JMenuItem("About");
		about.addActionListener(new ActionListener() {

			@Override
			public void actionPerformed(ActionEvent arg0) {
				BAbout about = new BAbout();
				about.getAbout();

			}

		});
		helpMenu.add(about);
		main.add(helpMenu);
		frame.setJMenuBar(main);

		controls.add(play);
		controls.add(pause);
		controls.add(stop);
		controls.add(loop);
		
		text.add(time);
		text.setBorder(BorderFactory.createEmptyBorder(10, 10, 10, 10));
		
		
		//slide.add(time);
		slide.add(text);
		slide.add(slider);
		frame.add(slide);
		frame.add(controls);
		frame.setLayout(new GridLayout(0, 1));

		frame.setLocation(dim.width / 2 - frame.getSize().width / 2, dim.height / 2 - frame.getSize().height / 2);
		frame.setVisible(true);

	}

}
```

***
# sampleAudioPlayer.java (Dec 4, 2019)

```


import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.io.File;
import java.io.FileNotFoundException;
import java.io.IOException;

import javax.sound.sampled.AudioInputStream;
import javax.sound.sampled.AudioSystem;
import javax.sound.sampled.Clip;
import javax.sound.sampled.LineUnavailableException;
import javax.sound.sampled.UnsupportedAudioFileException;
import javax.swing.Timer;

@SuppressWarnings("unused") // they are used, the operation is done in the constructor.
public class sampleAudioPlayer {
	Long currentFrame;
	Clip clip;
	String status;
	AudioInputStream audioInputStream;
	// static String filePath;
	boolean looping = false;
	String error = "000";
	File file;

	public sampleAudioPlayer(File f) {
		try {
			file = f;
			audioInputStream = AudioSystem.getAudioInputStream(file.getAbsoluteFile());
			clip = AudioSystem.getClip();
			clip.open(audioInputStream);
		} catch (FileNotFoundException e) {
			errorWindow four = new errorWindow(e, "004");
			e.printStackTrace();
		} catch (UnsupportedAudioFileException e) {
			errorWindow one = new errorWindow(e, "001");
			e.printStackTrace();
		} catch (IOException e) {
			errorWindow two = new errorWindow(e, "002");
			e.printStackTrace();
		} catch (LineUnavailableException e) {
			errorWindow three = new errorWindow(e, "003");
			e.printStackTrace();
		}
	}

	public int length() {
		return clip.getFrameLength();
	}

	public int current() {
		int frame = 0;
		if (clip.getFramePosition() > clip.getFrameLength()) {
			frame = Math.abs((clip.getFrameLength() * (clip.getFramePosition() / clip.getFrameLength()))
					- clip.getFramePosition());
		} else {
			frame = clip.getFramePosition();
		}
		return frame;
	}

	public int currentSec() {
		long current = clip.getMicrosecondPosition();
		if (current > clip.getMicrosecondLength()) {
			current -= clip.getMicrosecondLength();
		}
		// System.out.println(current);
		int second = (int) (current * Math.pow(10, -6));
		// System.out.println(second);
		return second;
	}

	public int lengthSec() {
		long length = clip.getMicrosecondLength();
		int secondLength = (int) (length * Math.pow(10, -6));
		// System.out.println(secondLength);
		return secondLength;
	}

	public String timeFormatted() {
		String formatted = "";

		// current sec //length sec

		int second = currentSec();
		int minute = 0;
		if (second > 60) {
			minute = second / 60;
			second -= 60 * (second / 60);
		}
		if (second < 10) {
			formatted += ("" + minute + ":0" + second);
		} else {
			formatted += ("" + minute + ":" + second);
		}

		formatted += " / ";

		second = lengthSec();
		minute = 0;
		if (second > 60) {
			minute = second / 60;
			second -= 60 * (second / 60);
		}
		if (second < 10) {
			formatted += ("" + minute + ":0" + second);
		} else {
			formatted += ("" + minute + ":" + second);
		}

		return formatted;
	}

	public void play() {
		clip.start();
		status = "playing";
	}

	public void pause() {
		if (status.equals("paused")) {
			System.out.println("audio is already paused");
			return;
		}
		this.currentFrame = this.clip.getMicrosecondPosition();
		clip.stop();
		status = "paused";
	}

	public void resumeAudio() {
		try {
			if (status.equals("play")) {
				System.out.println("Audio is already " + "being played");
				return;
			}
			clip.close();
			resetAudioStream();
			clip.setMicrosecondPosition(currentFrame);
			this.play();
		} catch (FileNotFoundException e) {
			errorWindow four = new errorWindow(e, "004");
			e.printStackTrace();
		} catch (UnsupportedAudioFileException e) {
			errorWindow one = new errorWindow(e, "001");
			e.printStackTrace();
		} catch (IOException e) {
			errorWindow two = new errorWindow(e, "002");
			e.printStackTrace();
		} catch (LineUnavailableException e) {
			errorWindow three = new errorWindow(e, "003");
		}

	}

	public void restart() {
		try {
			clip.stop();
			clip.close();
			resetAudioStream();
			currentFrame = 0L;
			clip.setMicrosecondPosition(0);
			this.play();
		} catch (FileNotFoundException e) {
			errorWindow four = new errorWindow(e, "004");
			e.printStackTrace();
		} catch (UnsupportedAudioFileException e) {
			errorWindow one = new errorWindow(e, "001");
			e.printStackTrace();
		} catch (IOException e) {
			errorWindow two = new errorWindow(e, "002");
			e.printStackTrace();
		} catch (LineUnavailableException e) {
			errorWindow three = new errorWindow(e, "003");
		}
	}

	public void stop() {
		if (status.equals("playing") || status.equals("paused")) {
			currentFrame = 0L;
			clip.stop();
			clip.close();
		}
	}

	public void jump(long c) {
		if (c > 0 && c < clip.getMicrosecondLength()) {
			try {
				clip.stop();
				clip.close();
				resetAudioStream();
				currentFrame = c;
				clip.setMicrosecondPosition(c);
				this.play();
			} catch (FileNotFoundException e) {
				errorWindow four = new errorWindow(e, "004");
				e.printStackTrace();
			} catch (UnsupportedAudioFileException e) {
				errorWindow one = new errorWindow(e, "001");
				e.printStackTrace();
			} catch (IOException e) {
				errorWindow two = new errorWindow(e, "002");
				e.printStackTrace();
			} catch (LineUnavailableException e) {
				errorWindow three = new errorWindow(e, "003");
			}
		}
	}

	public long length1() {
		return clip.getMicrosecondLength();
	}

	public void resetAudioStream() throws UnsupportedAudioFileException, IOException, LineUnavailableException {
		audioInputStream = AudioSystem.getAudioInputStream(file.getAbsoluteFile());
		clip.open(audioInputStream);
	}

	public void loop() {
		clip.loop(Clip.LOOP_CONTINUOUSLY);
		if (!looping) {
			if (lengthSec() < 10) {
				ActionListener taskPerformed = new ActionListener() {
					public void actionPerformed(ActionEvent e) {
						if (currentSec() > lengthSec()) {
							restart();
						}
					}
				};
				Timer t = new Timer(1, taskPerformed);
				t.start();
			}
		} else {
			try {
				clip.stop();
				long pos = clip.getLongFramePosition();
				clip.close();
				resetAudioStream();
				jump(pos);
			} catch (FileNotFoundException e) {
				errorWindow four = new errorWindow(e, "004");
				e.printStackTrace();
			} catch (UnsupportedAudioFileException e) {
				errorWindow one = new errorWindow(e, "001");
				e.printStackTrace();
			} catch (IOException e) {
				errorWindow two = new errorWindow(e, "002");
				e.printStackTrace();
			} catch (LineUnavailableException e) {
				errorWindow three = new errorWindow(e, "003");
			}

		}
	}

}
```

***
# SampleGUI.java (Dec 20, 2019)

```
import java.awt.Color;
import java.awt.Dimension;
import java.awt.GridBagLayout;
import java.awt.GridLayout;
import java.awt.Image;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.awt.event.MouseEvent;
import java.awt.event.MouseListener;
import java.io.File;
import java.io.IOException;
import java.net.MalformedURLException;
import java.net.URL;

import javax.imageio.ImageIO;
import javax.swing.BorderFactory;
import javax.swing.ImageIcon;
import javax.swing.JButton;
import javax.swing.JFileChooser;
import javax.swing.JFrame;
import javax.swing.JLabel;
import javax.swing.JMenu;
import javax.swing.JMenuBar;
import javax.swing.JMenuItem;
import javax.swing.JPanel;
import javax.swing.JSlider;
import javax.swing.Timer;
import javax.swing.filechooser.FileNameExtensionFilter;

public class SampleGUI {

	private Dimension dim;

	private String fileName;
	private File file;

	private boolean stopped;
	private boolean loopState;

	private sampleAudioPlayer sample;

	public SampleGUI(Dimension d, File f) {
		stopped = true;
		loopState = false;
		file = f;
		dim = d;
		fileName = file.getName();
	}

	public void show() {
		JFrame frame = new JFrame(fileName + " - Audio Player");
		frame.setResizable(false);
		frame.setSize(400, 200);

		frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

		JPanel controls = new JPanel(new GridLayout(0, 4));
		JPanel slide = new JPanel(new GridLayout(0, 2, 5, 5));
		JPanel text = new JPanel(new GridLayout(0,1,5,5));
		text.setLayout(new GridBagLayout());

		sample = new sampleAudioPlayer(file.getAbsoluteFile());

		JButton play = new JButton("Play");
		Image playimg = null;
		try {
			playimg = ImageIO.read(new URL("https://bitterli.us/java/audio/Play.gif").openStream());
			play.setText("");
		} catch (MalformedURLException e1) {
			errorWindow window = new errorWindow(e1, "005");
			window.show();
			e1.printStackTrace();
		} catch (IOException e1) {
			errorWindow window = new errorWindow(e1, "006");
			window.show();
			e1.printStackTrace();
		}
		play.setIcon(new ImageIcon(playimg));

		JButton pause = new JButton("Pause");
		Image pauseimg = null;
		try {
			pauseimg = ImageIO.read(new URL("https://bitterli.us/java/audio/Pause.png").openStream());
			pause.setText("");
		} catch (MalformedURLException e1) {
			errorWindow window = new errorWindow(e1, "005");
			window.show();
			e1.printStackTrace();
		} catch (IOException e1) {
			errorWindow window = new errorWindow(e1, "006");
			window.show();
			e1.printStackTrace();
		}
		pause.setIcon(new ImageIcon(pauseimg));

		JButton stop = new JButton("Stop");
		Image stopimg = null;
		try {
			stopimg = ImageIO.read(new URL("https://bitterli.us/java/audio/Stop.gif").openStream());
			stop.setText("");
		} catch (MalformedURLException e1) {
			errorWindow window = new errorWindow(e1, "005");
			window.show();
			e1.printStackTrace();
		} catch (IOException e1) {
			errorWindow window = new errorWindow(e1, "006");
			window.show();
			e1.printStackTrace();
		}
		stop.setIcon(new ImageIcon(stopimg));

		JButton loop = new JButton("Loop");
		Image loopimg = null;
		try {
			loopimg = ImageIO.read(new URL("https://bitterli.us/java/audio/Loop.png").openStream());
			loop.setText("");
		} catch (MalformedURLException e1) {
			errorWindow window = new errorWindow(e1, "005");
			window.show();
			e1.printStackTrace();
		} catch (IOException e1) {
			errorWindow window = new errorWindow(e1, "006");
			window.show();
			e1.printStackTrace();
		}
		loopimg = loopimg.getScaledInstance(15, 15, 0);
		loop.setIcon(new ImageIcon(loopimg));

		JLabel time = new JLabel(sample.currentSec() + " / " + sample.lengthSec());

		play.setPreferredSize(new Dimension(40, 40));
		play.setBackground(Color.LIGHT_GRAY);

		pause.setPreferredSize(new Dimension(40, 40));
		pause.setBackground(Color.LIGHT_GRAY);

		stop.setPreferredSize(new Dimension(40, 40));
		stop.setBackground(Color.LIGHT_GRAY);

		loop.setPreferredSize(new Dimension(40, 40));
		loop.setBackground(Color.LIGHT_GRAY);

		JSlider slider = new JSlider(0, 100, 0);
		slider.setPaintLabels(true);

		slider.setPreferredSize(new Dimension(40, 40));

		play.addActionListener(new ActionListener() {

			public void actionPerformed(ActionEvent e) {
				if (stopped) {
					sample.restart();
					stopped = false;
				} else {
					sample.play();
				}
			}

		});

		pause.addActionListener(new ActionListener() {

			public void actionPerformed(ActionEvent e) {
				sample.pause();
			}
		});

		stop.addActionListener(new ActionListener() {

			public void actionPerformed(ActionEvent e) {
				sample.stop();
				stopped = true;
			}
		});

		loop.addActionListener(new ActionListener() {

			public void actionPerformed(ActionEvent e) {
				if (!loopState) {
					loop.setBackground(Color.GRAY);
					loopState = true;
				} else {
					loop.setBackground(Color.LIGHT_GRAY);
					loopState = false;
				}

				sample.loop();
			}
		});

		ActionListener taskPerformed = new ActionListener() {
			public void actionPerformed(ActionEvent e) {
				// sets the slider
				int getSliderValue = (int) (((double) sample.current() / (double) sample.length()) * 100);
				slider.setValue(getSliderValue);

				// sets the JLabel
				time.setText(sample.timeFormatted());
			}
		};
		Timer t = new Timer(100, taskPerformed);
		t.start();

		slider.addMouseListener(new MouseListener() {

			@Override
			public void mouseClicked(MouseEvent e) {
				int mousePos = e.getX() / 2;
				long s = ((sample.length1() * mousePos / 100));
				sample.jump(s);
			}

			@Override
			public void mouseEntered(MouseEvent e) {
			}

			@Override
			public void mouseExited(MouseEvent e) {
			}

			@Override
			public void mousePressed(MouseEvent e) {
			}

			@Override
			public void mouseReleased(MouseEvent e) {
			}

		});

		JMenuBar main = new JMenuBar();
		WrapLayout layout = new WrapLayout(WrapLayout.LEFT, 0, 0);
		main.setLayout(layout);
		JMenu fileMenu = new JMenu("File");
		JMenuItem open = new JMenuItem("Open");
		open.addActionListener(new ActionListener() {

			@Override
			public void actionPerformed(ActionEvent arg0) {
				getFile();
				if (fileType().equals("mid")) {
					sample.stop();
					frame.dispose();
					MidiGUI midi = new MidiGUI(dim, file);
					midi.show();
				} else if (fileType().equals("mp4")) {
					sample.stop();
					frame.dispose();
					VideoGUI vid = new VideoGUI(dim, file);
					vid.show();
				} else {
					sample.stop();
					sample = new sampleAudioPlayer(file.getAbsoluteFile());

					if (loopState) {
						loop.setBackground(Color.LIGHT_GRAY);
						loopState = false;
					}
				}

			}

			private String fileType() {
				String fileName = file.getName();
				String fileType = "";
				for (int i = fileName.length() - 3; i < fileName.length(); i++) {
					fileType += fileName.substring(i, i + 1);
				}
				return fileType;
			}

			private void getFile() {
				JFileChooser j = new JFileChooser();
				j.setFileFilter(new FileNameExtensionFilter("Media Files", "wav", "au", "aif", "mid", "mp4"));
				j.showOpenDialog(null);
				file = j.getSelectedFile();

			}

		});
		fileMenu.add(open);

		JMenuItem close = new JMenuItem("Close");
		close.addActionListener(new ActionListener() {

			@Override
			public void actionPerformed(ActionEvent e) {
				frame.dispose();
			}

		});
		fileMenu.add(close);

		main.add(fileMenu);

		JMenu helpMenu = new JMenu("Help");

		JMenuItem about = new JMenuItem("About");
		about.addActionListener(new ActionListener() {

			@Override
			public void actionPerformed(ActionEvent arg0) {
				BAbout about = new BAbout();
				about.getAbout();

			}

		});

		helpMenu.add(about);
		main.add(helpMenu);
		
		frame.setJMenuBar(main);
		controls.add(play);
		controls.add(pause);
		controls.add(stop);
		controls.add(loop);
		
		text.add(time);
		text.setBorder(BorderFactory.createEmptyBorder(10, 10, 10, 10));
		
		slide.add(text);
		slide.add(slider);
		frame.add(slide);
		frame.add(controls);
		frame.setLayout(new GridLayout(0, 1));

		frame.setLocation(dim.width / 2 - frame.getSize().width / 2, dim.height / 2 - frame.getSize().height / 2);
		frame.setVisible(true);

	}

}
```

***
